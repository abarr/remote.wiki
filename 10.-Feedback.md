### GenServer

It does not feel right to have the `GenServer` acting on the database, I would feel more comfortable if it exposed calls that provided the `:max_number` value and allows the `:timestamp` value to be updated.

If the `GenServer` is going to be acting directly on a database maybe it should be a separate application and the Phoenix API solution access it as a dependency. In that way, the `GenServer` would own and control its own data and the API would access it as a service without any knowledge of the data storage. 

