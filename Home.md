Setup Selenium codebase in IntelliJ

Install bazel using `brew install bazel`

Install the Bazel IntelliJ plugin

![image](https://user-images.githubusercontent.com/909773/201110854-668650a5-8707-48f6-ad77-41e818d02d8a.png)

Plugin home page: https://plugins.jetbrains.com/plugin/8609-bazel

This is how my bazel settings look like in IntelliJ (To setup buildifier run `brew install buildifier`)

![image](https://user-images.githubusercontent.com/909773/201111225-f9846bf4-8bb0-40ba-9664-c77b210d0f69.png)

Now click Import Bazel project button

![image](https://user-images.githubusercontent.com/909773/201111300-5cf46fa0-14ef-4c5b-8781-686ba0216a01.png)

Choose the home directory for bazel in the next screen (The directory where the `WORKSPACE` file exists)

![image](https://user-images.githubusercontent.com/909773/201111507-a731f7da-d10d-448c-810f-e0fc88ee7ec5.png)

In the next screen choose Generate from BUILD file and choose `java/BUILD.bazel`

![image](https://user-images.githubusercontent.com/909773/201111631-ddf6696b-1288-41eb-b233-f6f9c21aef18.png)

The last screen which contains the create button should look like this

![image](https://user-images.githubusercontent.com/909773/201111836-03cdec8d-6d89-4235-8353-c76fdaca91e3.png)

Now IntelliJ is going to spend sometime in setting up bazel build etc.,

Just to ensure that all is well, trigger a bazel sync explicitly by choosing `Bazel > Sync > Sync Project with BUILD files`.

That should do it. You should now be ready to go with working with the selenium codebase within IntelliJ.






