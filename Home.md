# Building the runner
In order to build the mspec ReSharper runner you need following tools:
* Visual Studio 2015
* Ruby https://www.ruby-lang.org/en/downloads/
* RubyGems https://rubygems.org/
* Bundler http://bundler.io/ 

Before calling one of the build scripts `build.cmd`, `build-release.cmd` or `build-debug.cmd` make sure you issued the command `bundle install` in order to install all needed gems.

# Creating package
Create the folder `../nugets` relatively to your checkout location if it does not exist. Then run the command `build-release.cmd createpackage` or `build-debug.cmd createpackage` in order to create the NuGet package for the runner.

# Testing the runner
If you want to test the runner, install the target version of ReSharper first. Then start Visual Studio and open the ReSharper options dialog. There you have to add a new extension source, containing the built package.
![ReSharper Options](https://raw.githubusercontent.com/wiki/machine/machine.specifications.runner.resharper/ReSharper-Options-PackageSource.png)

Now you can install the runner using the ReSharper extensions manager:
![ReSharper Extensions Manager](https://raw.githubusercontent.com/wiki/machine/machine.specifications.runner.resharper/ReSharper-ExtensionsManager.png)
