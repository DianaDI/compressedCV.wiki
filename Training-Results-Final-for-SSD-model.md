### Please refer to the config file in each specified folder for hyperparameter information.

All the data can be found on /home/ubuntu/data

## 1. Baseline: 100% bmp files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training100_bmp
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | 2.352968 |
| localization_loss        | 1.250106 |
| Bicycle                  | 0.002146 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.255653 |
| Ignored                  | nan      |
| Motorbike                | 0        |
| PassengerCar             | 0.537846 |
| Pedestrian               | 0.060617 |
| Truck                    | 0.412823 |
| Van                      | 0.292274 |
| mAP at 0.5IOU            | 0.482949 |
| Test+Train Data Size     | 274 GB   |

## 2. Baseline: 100% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training100
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | TRAINING |
| localization_loss        | 1.250106 |
| Bicycle                  | 0.002146 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.255653 |
| Ignored                  | nan      |
| Motorbike                | 0        |
| PassengerCar             | 0.537846 |
| Pedestrian               | 0.060617 |
| Truck                    | 0.412823 |
| Van                      | 0.292274 |
| mAP at 0.5IOU            | PENDING  |
| Test+Train Data Size     | 51 GB    |

## 3. 40% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training40
Results:

| Quality                  | 40       |
|--------------------------|----------|
| classification_loss      | 2.361523 |
| localization_loss        | 1.245563 |
| Bicycle                  | 0.003210 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.229718 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.543328 |
| Pedestrian               | 0.065265 |
| Truck                    | 0.413960 |
| Van                      | 0.286167 |
| mAP at 0.5IOU            | 0.488371 |
| Test+Train Data Size     | 4 GB     |

## 4. 30% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training30
> (Note: I have stopped the training at 12k steps because it was night and I wanted to start another training so that it could run overnight. I will resume this training later.)

Results:

| Quality                  | 30       |
|--------------------------|----------|
| classification_loss      | 2.372779 |
| localization_loss        | 1.269795 |
| Bicycle                  | 0.002784 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.241317 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.537884 |
| Pedestrian               | 0.066963 |
| Truck                    | 0.412930 |
| Van                      | 0.295425 |
| mAP at 0.5IOU            | 0.482633 |
| Test+Train Data Size     | 3.5 GB   |

## 5. 20% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training20
Results:

| Quality                  | 20       |
|--------------------------|----------|
| classification_loss      | 2.411104 |
| localization_loss        | 1.284621 |
| Bicycle                  | 0.004206 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.250024 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.530506 |
| Pedestrian               | 0.066997 |
| Truck                    | 0.402706 |
| Van                      | 0.279404 |
| mAP at 0.5IOU            | 0.477106 |
| Test+Train Data Size     | 2.9 GB   |

## 6. 10% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training10
Results:

| Quality                  | 10       |
|--------------------------|----------|
| classification_loss      | 2.510747 |
| localization_loss        | 1.332975 |
| Bicycle                  | 0.001299 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.223775 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.522283 |
| Pedestrian               | 0.061378 |
| Truck                    | 0.397359 |
| Van                      | 0.267646 |
| mAP at 0.5IOU            | 0.468544 |
| Test+Train Data Size     | 2.3 GB   |

## 7. 5% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training5
Results:

| Quality                  | 5        |
|--------------------------|----------|
| classification_loss      | 2.697109 |
| localization_loss        | 1.459186 |
| Bicycle                  | 0.000737 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.190448 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.496302 |
| Pedestrian               | 0.042236 |
| Truck                    | 0.353111 |
| Van                      | 0.234645 |
| mAP at 0.5IOU            | 0.441664 |
| Test+Train Data Size     | 1.9 GB   |

## 8. 1% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training1
Results:

| Quality                  | 1        |
|--------------------------|----------|
| classification_loss      | 3.029760 |
| localization_loss        | 1.678186 |
| Bicycle                  | 0.000195 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.181443 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.449259 |
| Pedestrian               | 0.037644 |
| Truck                    | 0.306344 |
| Van                      | 0.194870 |
| mAP at 0.5IOU            | 0.398075 |
| Test+Train Data Size     | 1.8 GB   |