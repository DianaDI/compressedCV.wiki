### Please refer to the config file in each specified folder for hyperparameter information.

All the data can be found on /home/ubuntu/data

## 1. Baseline: 100% bmp files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/ktraining100_bmp
```
Manually stopped at 15.2k steps
```
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | 0.233760 |
| localization_loss        | 0.290874 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.000000 |
| Ignored                  | nan      |
| Motorbike                | 0        |
| PassengerCar             | 0.746674 |
| Pedestrian               | 0.299413 |
| Truck                    | 0.498222 |
| Van                      | 0.219089 |
| mAP at 0.5IOU            | 0.675958 |
| Test+Train Data Size     | 274 GB   |

## 2. Baseline 100% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/ktraining100
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | 0.139131 |
| localization_loss        | 0.201432 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.000000 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.751003 |
| Pedestrian               | 0.280666 |
| Truck                    | 0.489217 |
| Van                      | 0.254396 |
| mAP at 0.5IOU            | 0.678267 |
| Test+Train Data Size     | 51 GB    |

## 3. 40% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training40
Results:

| Quality                  | 40       |
|--------------------------|----------|
| classification_loss      | 0.161825 |
| localization_loss        | 0.229288 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.021595 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.751315 |
| Pedestrian               | 0.280298 |
| Truck                    | 0.481068 |
| Van                      | 0.243241 |
| mAP at 0.5IOU            | 0.677882 |
| Test+Train Data Size     | 4 GB     |

## 4. 30% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/ktraining30
```
Manually stopped at 13.1k steps
```
Results:

| Quality                  | 30       |
|--------------------------|----------|
| classification_loss      | 0.229165 |
| localization_loss        | 0.294771 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.003322 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.735863 |
| Pedestrian               | 0.269486 |
| Truck                    | 0.490051 |
| Van                      | 0.241721 |
| mAP at 0.5IOU            | 0.664797 |
| Test+Train Data Size     | 3.5 GB   |

## 5. 20% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training20
Results:

| Quality                  | 20       |
|--------------------------|----------|
| classification_loss      | 0.162984 |
| localization_loss        | 0.232596 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.004271 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.736661 |
| Pedestrian               | 0.264639 |
| Truck                    | 0.463033 |
| Van                      | 0.253165 |
| mAP at 0.5IOU            | 0.663874 |
| Test+Train Data Size     | 2.9 GB   |

## 6. 10% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/ktraining10
```
Manually stopped at 18.5k steps
```
Results:

| Quality                  | 10       |
|--------------------------|----------|
| classification_loss      | 0.152682 |
| localization_loss        | 0.225291 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.000000 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.699323 |
| Pedestrian               | 0.201474 |
| Truck                    | 0.414628 |
| Van                      | 0.198691 |
| mAP at 0.5IOU            | 0.623507 |
| Test+Train Data Size     | 2.3 GB   |


## 7. 5% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training5
```
Manually stopped at 16.2k steps
```
Results:

| Quality                  | 5        |
|--------------------------|----------|
| classification_loss      | 0.272041 |
| localization_loss        | 0.347889 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.000000 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.637377 |
| Pedestrian               | 0.165283 |
| Truck                    | 0.335332 |
| Van                      | 0.134561 |
| mAP at 0.5IOU            | 0.562939 |
| Test+Train Data Size     | 1.9 GB   |

## 8. 1% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training1
Results:

| Quality                  | 1        |
|--------------------------|----------|
| classification_loss      | 0.220892 |
| localization_loss        | 0.295883 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.000000 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.540401 |
| Pedestrian               | 0.070079 |
| Truck                    | 0.241802 |
| Van                      | 0.068837 |
| mAP at 0.5IOU            | 0.467492 |
| Test+Train Data Size     | 1.8 GB   |