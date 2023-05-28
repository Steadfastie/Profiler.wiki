> This page serves as a walkthrough with code snippets and comments for this repository

## Optimistic lock
Feature is implemented in the [UpdateProfileCommandHandler](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerCQRS/CommandHandlers/UpdateProfileCommandHandler.cs#L70). The idea behind it is to locate the document being updated, perform additional tasks (such as inserting an event into another collection), and then compare timestamps. If another request has modified the document, the transaction is aborted. This idea was generously borrowed from [here](https://stackoverflow.com/questions/33928136/mongodb-optimistic-concurrency-control-with-net)
```
using var session = await _mongoClient.StartSessionAsync(cancellationToken: cancellationToken);
session.StartTransaction();
[...]
var existingProfile = await _profiles.Find(
                 session,
                 x => x.Id == request.UserProfile.Id)
                .FirstOrDefaultAsync(cancellationToken);
[...]
updateResult = await _profiles.UpdateOneAsync(
                session,
                profile => profile.Id == request.UserProfile.Id &&
                           profile.TimeStamp == existingProfile.TimeStamp,
                updateConfig,
                cancellationToken: cancellationToken);
[...]
await session.CommitTransactionAsync(cancellationToken: cancellationToken);
```

## File uploading
The implementation for file uploading can be found [here](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/Controllers/ProfilesController.cs#L107). It is a straightforward process using buffered model binding to physical storage, following the ([Microsoft docs example](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/Controllers/ProfilesController.cs#L107)) with `IFormFile` interface. The file is validated for [size](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/ProfileIO/FileSize.cs) and [extensions](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/ProfileIO/AllowedExtensions.cs), and after the IO operations, the picture location is updated in the database
```
var newFileName = ObjectId.GenerateNewId() + Path.GetExtension(requestFile.Image.FileName);
var filePath = Path.Combine(
    _targetPicturesPath,
    newFileName);

if (!Directory.Exists(_targetPicturesPath))
{
    Directory.CreateDirectory(_targetPicturesPath);
}

await using var stream = System.IO.File.Create(filePath);
await requestFile.Image.CopyToAsync(stream);

if (!string.IsNullOrEmpty(profile.PicturePath))
{
    System.IO.File.Delete(profile.PicturePath);
}
```

## Outbox pattern
When an update operation occurs, the [ProfileUpdatedEvent](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerCQRS/CommandHandlers/UpdateProfileCommandHandler.cs#L60) is inserted into a separate collection. This collection is periodically parsed by the [BackgroundEventManager](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerBusiness/BackgroundEventManager.cs) and [MessageBroker](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerBusiness/MessageBroker.cs). Each notification is sent in a `fire-and-forget` mode. It's important to note that this implementation is a mock and is based on the [Microsoft doc example](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services?view=aspnetcore-7.0&tabs=visual-studio#consuming-a-scoped-service-in-a-background-task)

## Global exception handler
[GlobalErrorHandlerMiddleware](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/Middleware/GlobalErrorHandlerMiddleware.cs) is responsible for implementing the global exception handler. It converts all exceptions to an [ErrorModel](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerIntegrations/System/ErrorModel.cs) response, preserving only the error message. This ensures that any exception intentionally thrown from within the architecture will be caught in
```
{
    "statusCode": 500,
    "message": "<message>"
}
```

## MongoDB setup
[MongoDBService](https://github.com/LexKutler/Profiler/blob/bf2ac890dc3e9423c49b99ce6041e9875d2cbeca/ProfilerWebAPI/Mongo/MongoDBService.cs) establishes connectivity with the MongoDB cluster. You can refer to the [Microsoft doc example](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mongo-app?view=aspnetcore-7.0&tabs=visual-studio) for reference. More about transactions [here](https://www.mongodb.com/developer/languages/csharp/transactions-csharp-dotnet/)

> NB a standalone MongoDB server would not suffice due to transactions usage. More on how to create cluster [here](https://www.mongodb.com/basics/clusters/mongodb-cluster-setup)
>> Additionally, please note that MongoDB has geo-restrictions, and maintaining a stable connection to [`cloud.mongodb.com`](https://cloud.mongodb.com/) should mean a seamless experience

## Unit tests
As stated in the README, the tests are executed through GitHub Actions ([link](https://github.com/LexKutler/Profiler/blob/master/.github/workflows/dotnet.yml))