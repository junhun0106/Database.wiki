# [Microsoft.Data.SqlClient] ExecuteNonQueryAsync occur UnobservedTaskException

#### exception log

```
Microsoft.Data.SqlClient.SqlException (0x80131904): A transport-level error has occurred when receiving results from the server. (provider: TCP Provider, error: 0 - An existing connection was forcibly closed by the remote host.)
---> System.ComponentModel.Win32Exception (10054): An existing connection was forcibly closed by the remote host.
   at Microsoft.Data.SqlClient.SqlConnection.OnError(SqlException exception, Boolean breakConnection, Action`1 wrapCloseInAction)
   at Microsoft.Data.SqlClient.TdsParser.ThrowExceptionAndWarning(TdsParserStateObject stateObj, Boolean callerHasConnectionLock, Boolean asyncClose)
   at Microsoft.Data.SqlClient.TdsParserStateObject.ThrowExceptionAndWarning(Boolean callerHasConnectionLock, Boolean asyncClose)
   at Microsoft.Data.SqlClient.TdsParserStateObject.ReadSniError(TdsParserStateObject stateObj, UInt32 error)
   at Microsoft.Data.SqlClient.TdsParserStateObject.ReadSni(TaskCompletionSource`1 completion)
   at Microsoft.Data.SqlClient.SqlCommand.BeginExecuteNonQueryInternalReadStage(TaskCompletionSource`1 completion)
   at Microsoft.Data.SqlClient.SqlCommand.BeginExecuteNonQueryInternal(CommandBehavior behavior, AsyncCallback callback, Object stateObject, Int32 timeout, Boolean inRetry, Boolean asyncWrite)
   at Microsoft.Data.SqlClient.SqlCommand.BeginExecuteNonQueryAsync(AsyncCallback callback, Object stateObject)
   at System.Threading.Tasks.TaskFactory`1.FromAsyncImpl(Func`3 beginMethod, Func`2 endFunction, Action`1 endAction, Object state, TaskCreationOptions creationOptions)
   at Microsoft.Data.SqlClient.SqlCommand.InternalExecuteNonQueryAsync(CancellationToken cancellationToken)
```

#### explanation

* exception 로그에서도 보이는 것 처럼 ExecuteNonQueryAsync은 아래와 같은 callstack으로 호출 됩니다.
  * ExecuteNonQueryAsync -> InternalExecuteNonQueryAsync -> Task<int>.Factory.FromAsync(...) -> 
  * BeginExecuteNonQueryAsync -> BeginExecuteNonQueryInternal -> BeginExecuteNonQueryInternalReadStage
  * ReadSni -> ReadSniError -> ThrowExceptionAndWarning -> OnError

```c#
 private IAsyncResult BeginExecuteNonQueryInternal(...)
{
  // ...
  TaskCompletionSource<object> localCompletion = new TaskCompletionSource<object>(stateObject);
  // ...

  try
  {
     // ...
     if (execNQ != null)
     {
       // ...
     }
     else
     {
        // throw exception!!
        BeginExecuteNonQueryInternalReadStage(localCompletion);
     }
  }
  catch(Exception ex)
  {
    // ...
    // not resolved localCompletion Task
    throw;
  }
```

* 이때 BeginExecuteNonQueryInternalReadStage 함수에서 throw가 발생 했을 때 localCompletion이 Resolve되지 않았기 때문에
* TaskScheduler.UnobservedTaskException으로 exception이 빠지게 됩니다.
* 굉장히 특별한 상황에서만 발생하는 에러이지만 확실한 버그이기 때문에 수정을 요청드립니다.

* 아래의 코드는 exception이 발생하는 케이스 입니다.
* _networkPacketTaskSource에 localCompletion이 셋팅되고, breakConnection이 발생 했을 경우 exception을 set하게 됩니다.
* 이후에  _connHandler.OnError에서 throw가 발생하게 되면, 위에서 설명한 케이스가 재현이 됩니다.

```c#
TdsParserStateObject.ReadSni(...)
{
 // ...
 _networkPacketTaskSource = completion;
 // ...
}

TdsParser.ThrowExceptionAndWarning(TdsParserStateObject stateObj, ...)
{
 if (breakConnection)
 {
   // ...

   // report exception to pending async operation
   // before OnConnectionClosed overrides the exception
   // due to connection close notification through references
   TaskCompletionSource<object> taskSource = stateObj._networkPacketTaskSource;
   if (taskSource != null)
   {
      taskSource.TrySetException(ADP.ExceptionWithStackTrace(exception));
   }
 }

   // ...

   // occur throw exception
  _connHandler.OnError(exception, breakConnection, wrapCloseAction);
  // else if (exception.Class >= TdsEnums.MIN_ERROR_CLASS)
  // {
  //    // It is an error, and should be thrown.  Class of TdsEnums.MIN_ERROR_CLASS
  //    // or above is an error, below TdsEnums.MIN_ERROR_CLASS denotes an info message.
  //    throw exception;
  // }
}
```


