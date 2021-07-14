## Github Actions
[Github Actions](https://github.com/features/actions) let you automate several workflows related to repository code changes. In the case of [easygit](https://github.com/Sharan-Babu/easygit), we have used Github Actions to lint our files and to publish a new version of our package to PyPI whenever we Release a specific state of our repository. Hence, we are able to maintain and upgrade our Python Package from Github itself. 

What is Linting?
Used to flag potential programming errors or maintain a consistent code style.

To know more about creating a Python Library, read: [Creating a Python Library](https://github.com/Sharan-Babu/easygit/wiki/Creating-a-Python-Library)

How to create Github Actions?
Go to the Actions tab available in your repository. Here, you can find workflow created by Github as well as other 3rd parties. Choose a suitable one for your use case. Basically, an action is triggered when a corresponding event occurs. Ex: Lint code each time code has been pushed or run test files whenever a Pull Request is created. This automation saves the maintainers, developers a lot of time and ensures that breaking changes aren't introduced in the codebase.

When a new Action is added to the repo, a subdirectory called `/.github/workflows/` is automatically created where you can find the YAML configuration files of all created actions. These config files can be changed as per your needs. You can also set up Action notifications. This is handy because you can enable email notifications to be triggered if someone tried to push new code and the new code failed the pre-written tests.

![actions file](https://github.com/Sharan-Babu/Paper-Search-ElasticSearch/blob/main/ac1.PNG)

For example, [here](https://github.com/Sharan-Babu/easygit/tree/main/.github/workflows), you can see that there are 2 files: `python-app.yml` and `python-publish.yml`. The first one is used to lint applications upon push and the second one to publish PyPI package upon release. The Github Actions Documentation is the best place to learn more about the configurable options. If your use case is common, you should easily be able to find relevant workflow online.

Inspecting Action runs:

![action runs](https://github.com/Sharan-Babu/Paper-Search-ElasticSearch/blob/main/ac2.PNG)

Individual run inspection:

![individual run](https://github.com/Sharan-Babu/Paper-Search-ElasticSearch/blob/main/ac3.PNG)

## Github Releases
What are Releases?
Github Releases let you create a downloadable snapshot of your repository. This lets users download any specific version of your repository. You can check out this repo's releases [here](https://github.com/Sharan-Babu/easygit/releases). 

![easygit Releases](https://github.com/Sharan-Babu/Paper-Search-ElasticSearch/blob/main/ac4.PNG)

## Github Secrets
A short note on SECRETS🔐:
They are encrypted environment variable which you can create in a repository. Visitors and other unauthorized people will not be able to see/access this key. This can come in handy when you want to store important configuration settings securely, store API keys or other deployment keys. For example, in this repo, you can find secret keys being used in one of the Github Actions and this key is called  `PYPI_KEY`. This key is required to publish newer versions of a library to PyPI and hence it has been used securely with the help of Github Secrets as it is not information to be shared. PyPI key can be created in the Settings section of the corresponding PyPI Project.

![Github Secrets](https://github.com/Sharan-Babu/Paper-Search-ElasticSearch/blob/main/ac5.PNG)

You can set up your own keys by navigating to the Secrets Section in your repository settings. In my case, the name of the key is `PYPI_KEY` so to access it in the Actions YAML File, you have to use the syntax:<br>
`${{ secrets.PYPI_KEY }}`