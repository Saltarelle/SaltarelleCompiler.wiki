&lt;Preliminary><br>
Until the project is officially released, you have to create your own NuGet feed that contains the Saltarelle packages. To do this, follow the [Building][build instructions] and then add the build output directory as a package source (Tools / Options / Package Manager / Package Sources).<br>
&lt;/Preliminary>

This getting started guide assumes that you have Visual Studio 2010, NuGet and Asp.net MVC 3 installed.

## Creating the projects

To produce any usable output, you will need two projects. First create a new Asp.net MVC3 Web Application, call it WebProject. Use the Razor view engine and the Internet application template. Then create a regular class library project. Call it ScriptProject.