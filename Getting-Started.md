&lt;Preliminary><br>
Until the project is officially released, you have to create your own NuGet feed that contains the Saltarelle packages. To do this, follow the [Building][build instructions] and then add the build output directory as a package source (Tools / Options / Package Manager / Package Sources).<br>
&lt;/Preliminary>

This getting started guide assumes that you have Visual Studio 2010, NuGet and Asp.net MVC 3 installed.

## Creating the projects

To produce any usable output, you will need two projects. First create a new Asp.net MVC3 Web Application, call it WebProject. Use the Razor view engine and the Internet application template. Then create a regular class library project. Call it ScriptProject.

## Make it a script project

Now it is time to transform the normal class library (ScriptProject) to a project that will compile to JavaScript. Open the package manager console (preliminary: make sure that your own Saltarelle feed is selected as the package source), make sure that ScriptProject is selected as the default project and type

`Install-Package Saltarelle.Compiler`

After this completes, your project uses the Saltarelle compiler whenever you build it (if you unload the project and open the .csproj you can see that the usual `<Import Project="Microsoft.CSharp.targets"/>` has been replaced with `<Import Project="Saltarelle.Compiler.targets"/>`). During installation it also removed all existing references since those will not work anymore.

If you try to compile it, you will get a lot of errors complaining about predefined types not being defined. That is because we haven't yet added a reference to our runtime library. To do that, go to the package manager console (ensure the correct source and project are selected) and type

`Install-Package Saltarelle.Runtime`

This will add a reference to the Saltarelle custom mscorlib to your project. It works immediately, but due to a Visual Studio bug you need to unload and reload the project before the reference is visible in the UI.