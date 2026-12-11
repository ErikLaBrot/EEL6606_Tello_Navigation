# Vision-based Tello navigation · EEL6606

**Erik LaBrot · University of West Florida · Fall 2023**

These two projects explore how a Tello drone can use an ArUco marker as a visual reference. Project 2 estimates a waypoint from a single observation. Project 3 uses repeated observations to update motion commands with feedback control.

> **Hardware warning**
> Both projects communicate with a physical drone. [Project 2 requests takeoff during startup](project-2/UI.py#L27-L30) without a separate confirmation. Treat this repository as historical source material. No flight testing was performed during consolidation.

## Project 2 · Waypoint planning

The [detector](project-2/detection.py) uses the corners of a square marker, camera calibration and OpenCV’s `solvePnP` to estimate the marker pose. The [planner](project-2/GlobalPlanner.py) translates the relative position into movement offsets. The [interface](project-2/UI.py) connects the video stream, detection and motion sequence.

## Project 3 · Feedback control

The [main program](project-3/main.py) separates drone communication, the user interface and control into processes connected by queues. The [marker detector](project-3/arucoDetection.py) estimates position and orientation. The [controller](project-3/Controller.py) uses four PID loops for lateral, longitudinal, vertical and yaw commands. The [Tello manager](project-3/telloManager.py) handles communication with the aircraft.

## Archive notes

The source preserves the camera calibration, marker dimensions and controller settings from the course setup. The submissions contain no flight logs or recordings from which to verify tracking performance.

| Original submission | Preserved Git tag |
| --- | --- |
| [Project 2 · November 2023](https://github.com/ErikCLabrot/EEL6606_Project2/tree/df4e8346c7b6fe8692df7b18000a9103496728df) | `project-2` |
| [Project 3 · November 2023](https://github.com/ErikCLabrot/EEL6606_Project3/tree/5f0c768d0161dbacdddb9b1b0098b7e318de8ba3) | `project-3` |

Each project directory preserves its original file contents and filenames. The tags point to the original commits before consolidation.
