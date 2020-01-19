### Please refer to the config file in each specified folder for hyperparameter information.

All the data can be found on /home/ubuntu/data

## 1. Baseline: 100% bmp files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/ftraining100_bmp
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | 0.169422 |
| localization_loss        | 0.247223 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.289679 |
| Ignored                  | nan      |
| Motorbike                | 0        |
| PassengerCar             | 0.771481 |
| Pedestrian               | 0.251673 |
| Truck                    | 0.549801 |
| Van                      | 0.406485 |
| mAP at 0.5IOU            | 0.702400 |
| Test+Train Data Size     | 274 GB   |

## 2. Baseline: 100% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/ftraining100
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | 0.158272 |
| localization_loss        | 0.235816 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.196923 |
| Ignored                  | nan      |
| Motorbike                | 0        |
| PassengerCar             | 0.771749 |
| Pedestrian               | 0.249349 |
| Truck                    | 0.535129 |
| Van                      | 0.413579 |
| mAP at 0.5IOU            | 0.701612 |
| Test+Train Data Size     | 51 GB    |

## 3. 40% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training40
Results:

| Quality                  | 40       |
|--------------------------|----------|
| classification_loss      | 0.189296 |
| localization_loss        | 0.269134 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.266728 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.760914 |
| Pedestrian               | 0.241998 |
| Truck                    | 0.523386 |
| Van                      | 0.404471 |
| mAP at 0.5IOU            | 0.691500 |
| Test+Train Data Size     | 4 GB     |

## 4. 30% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training30
Results:

| Quality                  | 30       |
|--------------------------|----------|
| classification_loss      | 0.202410 |
| localization_loss        | 0.280531 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.261838 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.757893 |
| Pedestrian               | 0.236638 |
| Truck                    | 0.533023 |
| Van                      | 0.391251 |
| mAP at 0.5IOU            | 0.688381 |
| Test+Train Data Size     | 3.5 GB   |

## 5. 20% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training20
Results:

| Quality                  | 20       |
|--------------------------|----------|
| classification_loss      | 0.139548 |
| localization_loss        | 0.218448 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.255758 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.742786 |
| Pedestrian               | 0.206329 |
| Truck                    | 0.499995 |
| Van                      | 0.380535 |
| mAP at 0.5IOU            | 0.670817 |
| Test+Train Data Size     | 2.9 GB   |

## 6. 10% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training10
Results:

| Quality                  | 10       |
|--------------------------|----------|
| classification_loss      | 0.177928 |
| localization_loss        | 0.261866 |
| Bicycle                  | 0.001299 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.085075 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.714294 |
| Pedestrian               | 0.174311 |
| Truck                    | 0.473739 |
| Van                      | 0.338396 |
| mAP at 0.5IOU            | 0.640900 |
| Test+Train Data Size     | 2.3 GB   |

## 7. 5% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training5
Results:

| Quality                  | 5        |
|--------------------------|----------|
| classification_loss      | 0.235936 |
| localization_loss        | 0.324133 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.118600 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.654166 |
| Pedestrian               | 0.123428 |
| Truck                    | 0.379594 |
| Van                      | 0.268954 |
| mAP at 0.5IOU            | 0.580661 |
| Test+Train Data Size     | 1.9 GB   |

## 8. 1% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/training1
Results:

| Quality                  | 1        |
|--------------------------|----------|
| classification_loss      | 0.253741 |
| localization_loss        | 0.337511 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.000000 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.552678 |
| Pedestrian               | 0.064737 |
| Truck                    | 0.271078 |
| Van                      | 0.167416 |
| mAP at 0.5IOU            | 0.482337 |
| Test+Train Data Size     | 1.8 GB   |