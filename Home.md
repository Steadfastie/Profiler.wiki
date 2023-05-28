# About
This page is created as a walkthrough with code snippets and comments to this repo
### Optimistic lock
Feature is implemented in [UpdateProfileCommandHandler](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerCQRS/CommandHandlers/UpdateProfileCommandHandler.cs#L70). The idea is to find document that is being updated, do side-quests (like inserting event to another collection), and then compare timestamps so that transaction is aborted if another request caused a change to that document. Idea was generously borrowed from [here](https://stackoverflow.com/questions/33928136/mongodb-optimistic-concurrency-control-with-net)
```
using var session = await _mongoClient.StartSessionAsync(cancellationToken: cancellationToken);
session.StartTransaction();

var existingProfile = await _profiles.Find(
                 session,
                 x => x.Id == request.UserProfile.Id)
                .FirstOrDefaultAsync(cancellationToken);
...
updateResult = await _profiles.UpdateOneAsync(
                session,
                profile => profile.Id == request.UserProfile.Id &&
                           profile.TimeStamp == existingProfile.TimeStamp,
                updateConfig,
                cancellationToken: cancellationToken);
...
await session.CommitTransactionAsync(cancellationToken: cancellationToken);
```
### File uploading
Implement [here](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/Controllers/ProfilesController.cs#L107). Nothing tricky at all, buffered model binding to physical storage ([Microsoft docs example](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/Controllers/ProfilesController.cs#L107)) was used with `IFormFile` interface. File is validated by [size](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/ProfileIO/FileSize.cs) and [extensions](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/ProfileIO/AllowedExtensions.cs). Picture location is updated in database after IO operations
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

### Outbox pattern
Update operation causes [ProfileUpdatedEvent insertion](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerCQRS/CommandHandlers/UpdateProfileCommandHandler.cs#L60) into separate collection. This collection is parsed every now and then by [BackgroundEventManager](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerBusiness/BackgroundEventManager.cs) and [MessageBroker](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerBusiness/MessageBroker.cs). Each notification is send in `fire-and-forget` mode. This fashion of exsecution is a mock. [Microsoft doc example](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services?view=aspnetcore-7.0&tabs=visual-studio#consuming-a-scoped-service-in-a-background-task) on which this implementation is based

### Global exception handler
Implemented in [GlobalErrorHandlerMiddleware](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerWebAPI/Middleware/GlobalErrorHandlerMiddleware.cs). Basically converts all exceptions to [ErrorModel](https://github.com/LexKutler/Profiler/blob/6b366d0b69982e6a990f9c9d9fade0c316f1293c/ProfilerIntegrations/System/ErrorModel.cs) response which preserves just a message. So be it any exception thrown deliberately deeper from the architecture will end up in 
```
{
    "statusCode": 500,
    "message": "<message>"
}
```

### Unit tests
As stated in READ.ME, test are run from github actions ([link](https://github.com/LexKutler/Profiler/blob/master/.github/workflows/dotnet.yml))