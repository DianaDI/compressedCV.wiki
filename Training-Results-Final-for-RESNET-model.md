### Please refer to the config file in each specified folder for hyperparameter information.

All the data can be found on /home/ubuntu/data

## 1. Baseline: 100% bmp files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/ktraining100_bmp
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
| mAP at 0.5IOU            | NA |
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

## 2. 10% jpg files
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