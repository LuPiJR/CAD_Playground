# CAD Playground

## AgentsInTheCloud workspace

Create a new workspace from this repository. AgentsInTheCloud builds
[`.agents-in-the-cloud/Dockerfile`](.agents-in-the-cloud/Dockerfile) on top of its
base image. If the workspace template has a custom Dockerfile override, clear
it to use this repository's Dockerfile. Existing workspaces keep their image.

### OpenSCAD GUI

Open **Desktop** from the workspace launcher. Then run this in the workspace
terminal to connect OpenSCAD to that desktop:

```bash
desktop=$(agents-in-the-cloud-desktop status) &&
  display=$(jq -er '.display' <<< "$desktop") &&
  xauthority=$(jq -er '.xauthority' <<< "$desktop") &&
  DISPLAY="$display" XAUTHORITY="$xauthority" openscad
```

### Headless STL export

No Desktop session is needed. To check the install and export a test cube:

```bash
openscad --version
printf 'cube(10);\n' > /tmp/openscad-smoke.scad
openscad -o /tmp/openscad-smoke.stl /tmp/openscad-smoke.scad
test -s /tmp/openscad-smoke.stl
```
