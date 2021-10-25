The following instructions are for how to setup the dev environment for the educational game (both M&K and VR versions). These instructions are currently different than the simulation as they each use different versions of Unity right now. It is suggested that you keep the educational game and simulation in separate project folders as to avoid breaking them.

1. Download and install [Unity Hub](https://unity3d.com/get-unity/download)
2. In Unity Hub, install Unity 2019.2.3f
![](https://i.imgur.com/2qhWKND.gif)
   * If you don't see the version on the list, [check the download archive](https://unity3d.com/get-unity/download/archive) for version 2019.2.3.
3. Log in to Unity Hub with your unity account
![](https://i.imgur.com/reQ0ico.gif)
4. Activate a license
![](https://i.imgur.com/EmHg1Na.gif)
5. Clone the [Github repository](https://github.com/YCPRadioTelescope/TelescopeVisualization)
6. Download assets.zip and Library.zip from [google drive](https://drive.google.com/drive/folders/1D3SBOvuBo3r_OWXfRD45HdYQnSoED68K?usp=sharing)
7. Extract the contents of Library.zip to the \TelescopeVisualization\RadioTelescope
![](https://i.imgur.com/DWh8hOI.gif)
8. Extract the contents of assets.zip to the TelescopeVisualization\RadioTelescope\Assets
![](https://i.imgur.com/L9zTDQZ.gif)
9. Open Unity and allow for assets and scripts to import (TAKES A LONG TIME)

## Possible Errors You Can Run Into
* Null reference exceptions
   * This can happen on changing versions of the code, updating new code on top of old code which would "change" the references to the script objects and the game objects. To fix this, you need to drag the game object (top left panel) to the relevant script panel to update the reference
