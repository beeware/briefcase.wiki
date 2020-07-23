# Common error messages

## Could not find dependency: someLIB.so.1
Sometime, running `briefcase dev`  will pass but when `briefcase build` returns a message like :
```
Could not find dependency: someLIB.so.1
```
It's probably due to a dependency existing inside the `dev environment`  but missing in `build environment` and which needs to be added there.
This can be achieved adding the required package in  `tool.briefcase.app.myapp.linux`-> [`system_requires`](https://briefcase.readthedocs.io/en/latest/reference/platforms/linux/appimage.html#system-requires) in pyproject.toml.
Usually you can find the missing dependency by searching https://packages.ubuntu.com/ (select xenial repository).