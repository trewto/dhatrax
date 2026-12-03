# DhakaTrax

DhakaTrax provides annotated vehicle images and timestamped vehicle trajectories derived from operational fixed-CCTV recordings at three signalized approaches in Dhaka, Bangladesh. The datasets support research on vehicle detection and tracking, traffic flow, approach speed, density, and video-timing reconstruction.

## Dataset access

| Dataset | Description | Link |
| --- | --- | --- |
| Annotated vehicle-image dataset | CCTV images annotated for ten locally relevant vehicle classes, suitable for training and evaluating vehicle-detection models. | [Roboflow Universe](https://universe.roboflow.com/arnob-roy/dhatrax) |
| Timestamped vehicle-trajectory dataset | Vehicle detections and trajectories with timing, tracking, class, normalized image-coordinate, and ground-coordinate information. | [Zenodo](https://zenodo.org/records/22157752) |

## Dataset overview

- Study locations: Banglamotor (BM), Bijoy Sarani (BS), and InterContinental (INT), Dhaka.
- Observation period: 06:00–18:00 at each site.
- Quality-controlled video duration: 35.21 hours.
- Recorded vehicle crossings: 66,277.
- Vehicle positions were converted from image coordinates to local ground coordinates in metres using site-specific planar homography calibration.
- Each trajectory includes two time sources: presentation timestamps (PTS) and nominal frame-rate time.
- Vehicle identities were linked across frames using ByteTrack.

## Processing workflow

1. Decode the original fixed-CCTV recordings while retaining frame-level timing information.
2. Detect vehicles using a fine-tuned YOLO26n model.
3. Link detections across consecutive frames using ByteTrack.
4. Convert image locations to local ground coordinates using site-specific homography calibration.
5. Reconstruct time using both PTS and nominal frame-rate time.
6. Calculate classified flow, approach speed, and density.

## Recommended use

The annotated image dataset can be used for vehicle-detector training and evaluation. The trajectory dataset can support traffic-flow analysis, speed and density estimation, trajectory analysis, tracking evaluation, and research on video-timing accuracy.

## Citation

If you use the trajectory dataset, please cite the citation shown on the [Zenodo record](https://zenodo.org/records/22157752). If you use the annotated images, please also cite or acknowledge the [Roboflow dataset](https://universe.roboflow.com/arnob-roy/dhatrax).

## License

Please follow the license and usage conditions stated on the corresponding Roboflow and Zenodo record pages.

## Data availability

The datasets are hosted externally because of their size. Use the links in the **Dataset access** section to view and download the latest available versions.

## Data Source and Acknowledgement

The original CCTV recordings used to develop DhakaTrax were obtained from the Dhaka Traffic Signal Project team. Their support in providing access to the CCTV recordings is gratefully acknowledged.

The annotated vehicle-image dataset and timestamped vehicle-trajectory dataset were subsequently developed through annotation, computer vision-based processing, and spatial and temporal reconstruction.
