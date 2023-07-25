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

  }
  catch(Exception ex)
  {
  }
```

* 이때 BeginExecuteNonQueryInternalReadStage 함수에서 throw가 발생 했을 때 localCompletion



SqlCommand.BeginExecuteNonQueryInternal line 1292 called BeginExecuteNonQueryInternalReadStage(localCompletion) API

BeginExecuteNonQueryInternalReadStage occur exception -> try-catch throw

```c#
TdsParserStateObject.ReadSni(...)
{
 // ...
 _networkPacketTaskSource = completion;
 // ...
}
```
-> ReadSniError -> ThrowExceptionAndWarning -> 

brokenConnect error set localCompletion.SetException

```c#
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


