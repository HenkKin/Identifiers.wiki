The Identifiers library solves the problem of using int or guid as a Id. An Id should be represented by a special type. This library gives you the Identifier type.

Before creating this type I was reading some great articles which helped me a lot.

https://andrewlock.net/using-strongly-typed-entity-ids-to-avoid-primitive-obsession-part-1/
https://www.martinfowler.com/bliki/ValueObject.html
https://lostechies.com/jimmybogard/2007/12/03/dealing-with-primitive-obsession/

This library is Cross-platform, supporting `netstandard2.1`.

## Setting up

Install via NuGet first:
`Install-Package Identifiers`

Identifiers has no dependencies. 

To use it:

```csharp
using Identifier;

public class Order
{
    public Identifier Id { get; set; }
    ...
```

### ASP.NET Core

If you're using ASP.NET Core and you want to use this Identifier type in your models, then you can use [Identifiers.AspNetCore](https://github.com/HenkKin/Identifiers.AspNetCore/) package which includes a `IServiceCollection.AddIdentifiers<[InternalClrType:short|int|long|Guid]>()` extension method, allowing you to register all needed RouteConstraints, ModelBinders and JsonConverters.

### EntityFrameworkCore

If you're using EntityFrameworkCore and you want to use this Identifier type in your entities, then you can use [Identifiers.EntityFrameworkCore](https://github.com/HenkKin/Identifiers.EntityFrameworkCore/) package which includes a `IServiceCollection.AddIdentifiers<[InternalClrType:short|int|long|Guid]>()` extension method, allowing you to register all needed RouteConstraints, ModelBinders and JsonConverters.

### Other

For more examples, check out the [samples](https://github.com/jbogard/MediatR/tree/master/samples) for working examples using:
* Autofac
* LightInject
* Castle Windsor
* DryIoc
* Ninject
* Simple Injector
* StructureMap
* Lamar
* Unity

These examples highlight all the features of MediatR including sync/async, request/response, pub/sub and more.

## Basics

MediatR has two kinds of messages it dispatches:
* Request/response messages, dispatched to a single handler
* Notification messages, dispatched to multiple handlers

### Request/response

The request/response interface handles both command and query scenarios. First, create a message:
```csharp
public class Ping : IRequest<string> { }
```
Next, create handler:
```csharp
public class PingHandler : IRequestHandler<Ping, string> {
    public Task<string> Handle(Ping request, CancellationToken cancellationToken) {
        return Task.FromResult("Pong");
    }
}
```

Finally, send a message through the mediator:

```csharp
var response = await mediator.Send(new Ping());
Debug.WriteLine(response); // "Pong"
```
In the case your message does not require a response, use the `AsyncRequestHandler<TRequest>` base class:
```csharp
public class OneWay : IRequest { }
public class OneWayHandlerWithBaseClass : AsyncRequestHandler<OneWay> {
    protected override Task Handle(OneWay request, CancellationToken cancellationToken) {
        // Twiddle thumbs
    }
}
```

Or if the request is completely synchronous, inherit from the base `RequestHandler` class:

```c#
public class SyncHandler : RequestHandler<Ping, string> {
    protected override string Handle(Ping request) {
        return "Pong";
    }
}
```

### Request types

There are two flavors of requests in MediatR - ones that return a value, and ones that do not:

 - `IRequest<T>` - the request returns a value
 - `IRequest` - the request does not return a value

To simplify the execution pipeline, `IRequest` inherits `IRequest<Unit>` where `Unit` represents a terminal/ignored return type.

Each request type has its own handler interface, as well as some helper base classes:

 - `IRequestHandler<T, U>` - implement this and return `Task<U>`
 - `RequestHandler<T, U>` - inherit this and return `U`

Then for requests without return values:

 - `IRequestHandler<T>` - implement this and you will return `Task<Unit>`.
 - `AsyncRequestHandler<T>` - inherit this and you will return `Task`.
 - `RequestHandler<T>` - inherit this and you will return nothing (`void`).

### Publishing

For notifications, first create your notification message:

```csharp
public class Ping : INotification { }
```

Next, create zero or more handlers for your notification:

```csharp
public class Pong1 : INotificationHandler<Ping> {
    public Task Handle(Ping notification, CancellationToken cancellationToken) {
        Debug.WriteLine("Pong 1");
        return Task.CompletedTask;
    }
}
public class Pong2 : INotificationHandler<Ping> {
    public Task Handle(Ping notification, CancellationToken cancellationToken) {
        Debug.WriteLine("Pong 2");
        return Task.CompletedTask;
    }
}
```

Finally, publish your message via the mediator:

```csharp
await mediator.Publish(new Ping());
```

#### Publish strategies

The default implementation of Publish loops through the notification handlers and awaits each one. This ensures each handler is run after one another.

Depending on your use-case for publishing notifications, you might need a different strategy for handling the notifications. Maybe you want to publish all notifications in parallel, or wrap each notification handler with your own exception handling logic.

A few example implementations can be found in [MediatR.Examples.PublishStrategies](https://github.com/jbogard/MediatR/tree/master/samples/MediatR.Examples.PublishStrategies). This shows four different strategies documented on the [PublishStrategy](https://github.com/jbogard/MediatR/blob/master/samples/MediatR.Examples.PublishStrategies/PublishStrategy.cs) enum.

## Polymorphic dispatch

Handler interfaces are contravariant:

```csharp
public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse> {
    Task<TResponse> Handle(TRequest message, CancellationToken cancellationToken);
}
public interface INotificationHandler<in TNotification> {
    Task Handle(TNotification notification, CancellationToken cancellationToken);
}
```

Containers that support generic variance will dispatch accordingly. For example, you can have an `INotificationHandler<INotification>` to handle all notifications.

## Async
Send/publish are async from the `IMediator` side, with corresponding sync and async-based interfaces/base classes for requests/responses/notification handlers.

Your handlers can use the async/await keywords as long as the work is awaitable:
```csharp
public class PingHandler : IRequestHandler<Ping, Pong> {
    public async Task<Pong> Handle(Ping request, CancellationToken cancellationToken) {
        await DoPong(); // Whatever DoPong does
    }
}
```
You will also need to register these handlers with your container of your choice, similar to the synchronous handlers shown above.
