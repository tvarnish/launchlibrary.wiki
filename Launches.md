The [Launch Library API](https://launchlibrary.net/) supplies copious amounts of information about upcoming (and past) rocket launches, including launch statuses, launch windows, rockets launched, agencies involved, missions launched, and launch service providers (LSPs) used.

The `launchlibrary` Python library has two functions relating to launches:

- [[NextLaunch|NextLaunch]]
- [[UpcomingLaunches|UpcomingLaunches]]

Information about the usage of these functions can be found at their respective Wiki pages.

## `Launch` namedtuple
Both `NextLaunch` and `UpcomingLaunches` return instances of the `Launch` namedtuple (`UpcomingLaunches` returns a list of these).

The `Launch` namedtuple is structured as follows:

**General Launch Information**
```
.id
.name
.videos
```

**Launch Window**
```
.window.start
.window.end
.window.net
.window.isostart
.window.isoend
.window.isonet
```

**Launch Status**
```
.status.holdreason
.status.failreason
.status.changed
.status.name
.status.description
.status.inhold
```

**Rocket Information**
```
.rocket.id
.rocket.name
.rocket.configuration
.rocket.familyname
.rocket.imageURL
.rocket.wikiURL
.rocket.agencies
```

**Launch Location**
```
.location.id
.location.name
.location.countrycode
.location.pads
```

**Launch Service Provider (LSP)**
```
.lsp.id
.lsp.name
.lsp.abbreviation
.lsp.countrycode
.lsp.wikiURL
```

For example, given the `Launch` object, `nextLaunch`, the start of the launch window can be accessed as follows:

```python
import launchlibrary

LaunchAPI = launchlibrary.LaunchLibrary()
nextLaunch = LaunchAPI.NextLaunch()

print(nextLaunch.window.start)
```

**Launch Videos**
The `.videos` property returns a list of video URLs that relate to the launch.

**Agencies**
When `.rocket.agencies` is accessed, a list of all the agencies involved is returned. The `Agency` namedtuple is structured like so:

```
.id
.name
.abbreviation
.countrycode
.wikiURL
```

**Launch Pads**
The `.location.pads` also returns a list of objects, this time of the launch pads used. These namedtuples are structured like so:

```
.id
.name
.latitude
.longitude
```