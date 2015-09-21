## Updating module

Use github API

1. List Tags
```
[
  {
    "name": "v0.1",
    "commit": {
      "sha": "c5b97d5ae6c19d5c5df71a34c7fbeeda2479ccbc",
      "url": "https://api.github.com/repos/octocat/Hello-World/commits/c5b97d5ae6c19d5c5df71a34c7fbeeda2479ccbc"
    },
    "zipball_url": "https://github.com/octocat/Hello-World/zipball/v0.1",
    "tarball_url": "https://github.com/octocat/Hello-World/tarball/v0.1"
  }
]
```

2.  Compare current version to latest/first tag?
3.  if greater, replace complete with tarball?
4.  if git tree included use diff and patch

## Auto complete Widgets

### Autocomplete Entry

An entry widget which spawns a listbox when typing something.

### Autocomplete Combo/Select

An combo box with an entry widget embedded that filters the box.
Inspired by the jquery widget select2.
