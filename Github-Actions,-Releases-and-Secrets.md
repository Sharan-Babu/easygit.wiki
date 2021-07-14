[Github Actions](https://github.com/features/actions) let you automate several steps of your workflow. In the case of [easygit](https://github.com/Sharan-Babu/easygit), we have used Github Actions to lint our files and to publish a new version of our package to PyPI whenever we Release a specific state of our repository. Hence, we are able to maintain and upgrade our Python Package from Github itself. 

What is Linting?
Used to flag potential programming errors or maintain a consistent code style.

To know more about creating a Python Library, read: [Creating a Python Library](https://github.com/Sharan-Babu/easygit/wiki/Creating-a-Python-Library)

How to create Github Actions?
Go to the Actions tab available in your repository. Here, you can find workflow created by Github as well as other 3rd parties. Choose a suitable one for your use case. Basically, an action is triggered when a corresponding event occurs. Ex: Lint code each time code has been pushed or run test files whenever a Pull Request is created. This automation saves the maintainers, developers a lot of time and ensures that breaking changes aren't introduced in the codebase.

When a new Action is added to the repo, a subdirectory called `/.github/workflow/` is created where you can find the YAML configuration files of all created actions. These config files can be changed as per your needs. You can also set up Action notifications. This is handy because you can enable email notifications to be triggered if someone tried to push new code and the new code failed the pre-written tests.

For example, [here](https://github.com/Sharan-Babu/easygit/tree/main/.github/workflows), you can see that there are 2 files: `python-app.yml` and `python-publish.yml`. The first one is used to lint applications upon push and the second one to publish PyPI package upon release. The Github Actions Documentation is the best place to learn more about the configurable options. If your use case is common, you should easily be able to find relevant workflow online.

What are Releases?
Github Releases let you create a downloadable snapshot of your repository. This lets users download any specific version of your repository. You can check out this repo's releases [here](https://github.com/Sharan-Babu/easygit/releases). 