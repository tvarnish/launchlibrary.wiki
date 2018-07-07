Welcome to the `launchlibrary` Python wrapper wiki! Here you can find documentation for this Python library.

## Installation
To get started with the library, you need to install it with the following command (as long as you have Python installed)

```
$ pip install launchlibrary
```

Once this has installed successfully, you're ready to go!

## Basic Usage
To use the library with Python, make sure to import the library first.

```python
import launchlibrary
```

Once the library has been imported, we can create an instance of the `LaunchLibrary()` class. This class contains all of the functions and definitions required to use the API.

```python
LaunchAPI = launchlibrary.LaunchLibrary()
```

Helpfully, no API key is required to use the Launch Library API, so we don't need to pass any argument to the class. Having setup the `LaunchLibrary()` class, we can begin using the API wrapper.

To call a function (such as the ones listed below), is as simple as

```python
nextLaunchEvent = LaunchAPI.NextLaunch()
```

taking `NextLaunch` as an example.

## API Wrapper Structure
The Launch Library API enables requests to be made for a number of categories of data. This API wrapper is split into the following methods and functions.

### Launches
- [NextLaunch]()
- [UpcomingLaunches]()