# Mitigating Short Walks Between Resets

This repository contains the Unity implementation for *Mitigating Short Walks Between Resets: Proactive Reset for Multi-user Redirected Walking* by ShangMing Zhu, Qiang Tong, Sen-Zhe Xu, Jin-Feng Li, Peng Hui Yuan, Wen-Yu Guo, Junyu Wu, and Song-Hai Zhang.

When multiple people share a physical tracking area, resolving one user–user conflict can leave little room to walk before the next reset. Our proactive reset module checks near-term steering options for approaching users. When the sampled options repeatedly fail to maintain the required separation, the module selects one user and requests an earlier reset through the existing reset routine. The underlying steering controller and regular reset conditions remain active.

The paper compares artificial potential field steering (APF) and APF with Optimal Space Partitioning (APF-OSP) for three to six simulated users. Across the eight tested settings, enabling proactive reset increased the first quartile (Q1) of walking distances between resets and did not increase mean total reset counts. A two- and three-user VR study provides descriptive deployment evidence.

![Comparison of a regular user–user reset and an earlier proactive reset in multi-user redirected walking](docs/readme/teaser.png)

*The paper illustrates how a regular reset can leave users with only a short walk before the next reset. The proactive method intervenes earlier for selected approaching pairs.*

## How the method works

1. **Find approaching pairs.** Use the Voronoi adjacency graph to identify neighboring users, then screen pairs by their closing speed.
2. **Check continued steering.** Forecast the pair's physical paths for four left/right curvature combinations. Determine whether any sampled combination maintains the required separation over the prediction horizon.
3. **Select one user to reset.** If none of the sampled combinations meets the criterion for the confirmation window, compare the two candidate reset actions by their minimum local directional clearance. Choose the action with the larger minimum clearance.
4. **Execute through the existing controller.** Dispatch the selected reset through the regular execution pipeline and continue steering through APF or APF-OSP.

The sampled-trajectory check estimates near-term steering feasibility. The directional-clearance score is used to choose the reset action.

## Environment

| Component | Version or requirement |
| --- | --- |
| Unity Editor | `2020.3.49f1c1`, as recorded in [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt) |
| Unity packages | Restore the versions in [manifest.json](Packages/manifest.json) and [packages-lock.json](Packages/packages-lock.json). The live VR setup uses XR Plug-in Management `4.2.1` and OpenXR `1.7.0`. |
| Git Large File Storage | Install Git LFS before opening the project so Unity can import the binary assets. |
| Quest client build | Android Build Support, including the SDK, NDK, and OpenJDK modules for this Unity version. The study used Meta Quest 3 and Quest 3S headsets with a host PC on the same local network. |

## Getting started

Clone the paper release and fetch its Git LFS assets.

```sh
git lfs install
git clone https://github.com/BistuCS/Mitigating-Short-Walks-Between-Resets.git
cd Mitigating-Short-Walks-Between-Resets
git lfs pull
```

Add the project root to Unity Hub and open it with the version listed above. Wait for Unity to finish importing assets and resolving packages.

### Run a paired simulation

The paper release omits the third-party nature assets used for the Quest environment. The paper's APF and APF-OSP simulations in `RDW Square 100.unity` build the physical and virtual boundaries and obstacles from the scene's 2D settings. Keep the `Simulation` profile and simulated user input for these runs. The Quest environment and Host Address are used for the live VR setup below.

1. Open `Assets/RDW/01 Scene/100/3/RDW Square 100.unity` and configure the scene before entering Play Mode. In the Hierarchy, select **RDWSimulation**. In **RDW Simulation Manager → Simulation Setting**, set **Experiment Profile** to `Simulation` and clear **Use Live VR Physical User Input**.
2. **Set the same user count in both places.** On **RDWSimulation**, expand **RDW Simulation Manager → Simulation Setting → Unit Settings** and set the array **Size** to the desired number of users. Then select **Virtual Shutter Actor** in the Hierarchy and set **Global Coordination Manager → Simulation Configuration → Total User Count** to the same number. For a three-user run, set both fields to `3`.
3. **Choose the baseline controller and resetter for every user.** On **RDWSimulation → RDW Simulation Manager → Simulation Setting → Unit Settings**, expand each array element. Set **Redirect Type** and **Reset Type** to one of these pairs. Unity may display the enum names with spaces.

   | Controller | Redirect Type | Reset Type |
   | --- | --- | --- |
   | APF | `APF` | `APF_R_Turn` |
   | APF-OSP | `APF_OSP` | `APF_R_Turn_OSP` |

4. **Toggle proactive reset.** On **RDWSimulation → RDW Simulation Manager → Simulation Setting → Proactive User Reset**, clear **Enable Strategy** for the baseline run and check it for the proactive run. Keep **Shadow Mode** cleared and leave regular user resets enabled in both runs. For the paper's proactive condition, set **Judge Mode** to `Recoverability`, **User Selection Mode** to `Arbitration`, **Prediction Horizon Seconds** to `3.0`, and **Reset Direction Mode** to `AwayFromOther`.
5. **Use the same seeds and stop condition for both runs.** On **Virtual Shutter Actor → Global Coordination Manager**, enable the comparison experiment option (`bUseCompareExperiment`) under **Experiment Mode**. Set the episode limit (`SimulationCount_max`) to `100` and **Target Distance Per User** to `200` m. The paper used a 10 m × 10 m physical space, 3–6 users, and the same [100 seeds](Assets/StreamingAssets/experiment_seeds_100.txt) for each condition. Enter Play Mode for the baseline run, then exit Play Mode, enable the proactive strategy, and run again with the same controller, resetter, user geometry, and target generation settings.

Run logs are written under `CGnA_DataLog/runs/<run-id>/`. Each run records its configuration in `manifest.json`, per-episode data in `raw/episode_summary.csv`, and reset intervals in `raw/inter_reset_distance.csv`. Compare runs by episode seed. The paper reports total reset count and the within-run Q1 of walking distances between consecutive resets as primary measures. See the [experiment log documentation](docs/architecture/experiment-log-system.md).

### Run a live VR session

To recreate the headset environment, obtain the original nature assets under your own license and rebuild the visual prefab locally. To test the live setup with a different visual environment, assign a local prefab to **LiveVRExperiment → Live VR Experiment Setup → Client Visual Environment Prefab**. When **Use Client Target Area Anchor Bounds** is enabled, the replacement prefab needs a `walkingArea` child with renderer or collider bounds that match the intended target area.

Use `Assets/RDW/01 Scene/RDW_liveStudy.unity` for both the Windows host and the Quest clients. Connect the PC and headsets to the same local network. On the PC, run `ipconfig` and note the IPv4 address of the network adapter connected to that network. Allow incoming UDP on port `47770` on the host, or use the same alternative port on the host and all clients.

1. **Configure the host scene.** Select **LiveVRExperiment → Live VR Experiment Setup**. Set **Mode** to `HostOnly`, enable live VR physical user input, and set **Expected User Count** to the number of headsets. Enable the live-space profile and set its boundary to the measured physical area. Match **Unit Settings → Size** and **Total User Count** to the same headset count as in the simulation instructions. On **RDWSimulation**, use the `LiveUser` experiment profile.
2. **Build the Quest client.** In the same scene, set **Live VR Experiment Setup → Mode** to `ClientOnly`, enter your PC's LAN IPv4 address in **Host Address**, and set **Host Pose Port** to `47770` or the port configured on the host. For a headset that has previously run the app, clear **Use Saved Client Host Connection** before building so the scene's Host Address takes effect. Save the scene. In Unity, open **File → Build Settings**, select **Android**, switch platforms, and make sure `RDW_liveStudy.unity` is the only enabled scene. Verify **OpenXR** and **Meta Quest Support** are enabled for Android under **Project Settings → XR Plug-in Management**. Connect a Quest with developer mode and USB debugging enabled, then select it as the **Run Device** and use **Build And Run**. Install the same APK on the remaining headsets.
3. **Connect.** Back in the Unity Editor on the PC, switch the build target to Windows, restore the scene's **Mode** to `HostOnly`, and enter Play Mode. Open the app on each Quest. Wait for the headsets to connect and check the host's user status to confirm each headset has its own user slot.
4. **Calibrate and start.** Mark a shared physical center and forward direction. Calibrate one participant at a time with the headset wearer standing on that center mark and facing forward. In the host's **LiveVR Host Controls** panel, select the participant's user ID with **User - / User +**, then click **Calibrate**. After calibrating, have the participant move to their assigned starting position within the measured boundary. Once everyone has a current calibrated pose and is safely spaced, click **Check Ready**, then **Start Run** when the host reports `Ready`.

Keep the physical layout, calibration procedure, and target sequences consistent across paired conditions. See the [multiplayer VR setup notes](docs/architecture/live-vr-multiplayer-user-experiment.md).

## Code map

| Path | Role |
| --- | --- |
| [Global coordination](Assets/RDW/02%20Script/GlobalCoordination/) | Collects user state, maintains the partition, and calls the proactive reset module. |
| [Proactive reset module](Assets/RDW/02%20Script/RDW_Scripts/ProactiveUserReset/) | Implements pair filtering, recoverability checks, reset-user selection, dispatch, and diagnostics. |
| [Live VR](Assets/RDW/02%20Script/LiveVRMultiplayer/) | Handles host–client communication, calibration, and live user input. |
| [Experiment logger](Assets/RDW/02%20Script/GM_DataRecord.cs) | Exports run configurations and CSV logs. |

## OSP foundations and license

This implementation builds on the Unity source code for **Optimal Space Partitioning (OSP)** by Sang-Bin Jeon and colleagues. OSP provides the upstream multi-user RDW framework and the dynamic space partitioning used in the APF-OSP baseline. This work adds the proactive reset module described above. [Original OSP repository](https://github.com/AppleParfait/OSP-Archive) · [OSP paper, ACM TOG / SIGGRAPH 2022](https://doi.org/10.1145/3528223.3530113)

The upstream BSD 3-Clause copyright, terms, and disclaimer are retained in [LICENSE](LICENSE).
