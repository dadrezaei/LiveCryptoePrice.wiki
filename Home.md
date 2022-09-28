To explain more about how it works:
There is a **hub** that the client connects to it and a **provider** which provides data.
In the hub_(PriceHub)_ you can find two methods: **OnConnectedAsync** and **OnDisconnectedAsync**. It is clear from their names when they are called. You don't need to call them. they will call automatically when the client connects or disconnects.
The provider_(PriceDataProvider)_ is Injected into the hub and in both hub's methods, we call the appropriate method of provider and also an action to be called on the client side and receiving price model_("UpdatePrice" in this case)_.
