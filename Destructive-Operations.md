### De-register

> :memo: These operations will run `Dispose()` on the objects if they implement `IDisposable`.

A specific registration can be removed with `Unregister<T>()`. The entire container can be purged with `UnregisterAll()`.  

`IocContainer` also implements `IDisposable`.

