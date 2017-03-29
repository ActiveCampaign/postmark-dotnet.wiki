Async + Await are great additions to the .net runetime. However, we have seen some cases where async methods end up blocking in different contexts.

In the case of ASP.net, the `SynchronizationContext` may have strange behaviors that can cause postmark-dotnet calls to "block", here's a great article about these quirks, and some options for how to resolve them:

https://blogs.msdn.microsoft.com/webdev/2012/11/19/all-about-httpruntime-targetframework/