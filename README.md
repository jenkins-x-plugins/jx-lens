# Lens Extension for working with Jenkins X

> **Deprecated and unsupported:** This extension does not work with Lens v6 and
> later. The Tekton breakpoints it relies on no longer function after the move
> to upstream Tekton. The repository is retained for historical reference.

This extension improves the UX around working with pipelines and preview environments.

## Install

```sh
mkdir -p ~/.k8slens/extensions
git clone https://github.com/jenkins-x-plugins/jx-lens.git
ln -s $(pwd)/jx-lens ~/.k8slens/extensions/jx-lens
```

## Build

To build the extension you can use `make` or run the `npm` commands manually:

```sh
cd jx-lens
make build
```

OR

```sh
cd jx-lens
npm install
npm run build
```
 
### Incremental building

If you want to watch for any source code changes and automatically rebuild the extension you can use:

```sh
npm start
```
       
Once the extension has been rebuilt inside `Lens` you can click on the `View -> Reload` menu item (or `R' keypress) to reload to see the new changes.

## Test

Open Lens application and navigate to a cluster. You should see "Certificates" in a menu.

## Uninstall

```sh
rm ~/.k8slens/extensions/jx-lens
```

Restart Lens application.
