### Please refer to the config file in each specified folder for hyperparameter information.

All the data can be found on /home/ubuntu/data

## 1. Baseline: 100% bmp files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training100_bmp
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | 2.279170 |
| localization_loss        | 0.695812 |
| Bicycle                  | 0.001878 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.353591 |
| Ignored                  | nan      |
| Motorbike                | 0        |
| PassengerCar             | 0.707092 |
| Pedestrian               | 0.154934 |
| Truck                    | 0.529435 |
| Van                      | 0.436302 |
| mAP at 0.5IOU            | 0.643760 |
| Test+Train Data Size     | 274 GB   |

## 2. Baseline: 100% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training100
Results:

| Quality                  | 100      |
|--------------------------|----------|
| classification_loss      | 2.277974 |
| localization_loss        | 0.695961 |
| Bicycle                  | 0.003028 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.372872 |
| Ignored                  | nan      |
| Motorbike                | 0        |
| PassengerCar             | 0.706990 |
| Pedestrian               | 0.149368 |
| Truck                    | 0.529740 |
| Van                      | 0.427381 |
| mAP at 0.5IOU            | 0.643047 |
| Test+Train Data Size     | 51 GB    |

## 3. 40% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training40
Results:

| Quality                  | 40       |
|--------------------------|----------|
| classification_loss      | 2.368762 |
| localization_loss        | 0.732524 |
| Bicycle                  | 0.000364 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.338437 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.697676 |
| Pedestrian               | 0.138939 |
| Truck                    | 0.510908 |
| Van                      | 0.414305 |
| mAP at 0.5IOU            | 0.632856 |
| Test+Train Data Size     | 4 GB     |

## 4. 30% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training30

Results:

| Quality                  | 30       |
|--------------------------|----------|
| classification_loss      | 2.364100 |
| localization_loss        | 0.729762 |
| Bicycle                  | 0.000359 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.354213 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.697649 |
| Pedestrian               | 0.137663 |
| Truck                    | 0.516576 |
| Van                      | 0.420954 |
| mAP at 0.5IOU            | 0.633058 |
| Test+Train Data Size     | 3.5 GB   |

## 5. 20% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training20
Results:

| Quality                  | 20       |
|--------------------------|----------|
| classification_loss      | 2.410715 |
| localization_loss        | 0.752890 |
| Bicycle                  | 0.000325 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.337121 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.693915 |
| Pedestrian               | 0.130097 |
| Truck                    | 0.496726 |
| Van                      | 0.413602 |
| mAP at 0.5IOU            | 0.628190 |
| Test+Train Data Size     | 2.9 GB   |

## 6. 10% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training10
Results:

| Quality                  | 10       |
|--------------------------|----------|
| classification_loss      | 2.535832 |
| localization_loss        | 0.820119 |
| Bicycle                  | 0.000055 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.304157 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.670660 |
| Pedestrian               | 0.114642 |
| Truck                    | 0.482273 |
| Van                      | 0.379911 |
| mAP at 0.5IOU            | 0.604801 |
| Test+Train Data Size     | 2.3 GB   |

## 7. 5% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training5
Results:

| Quality                  | 5        |
|--------------------------|----------|
| classification_loss      | 2.804251 |
| localization_loss        | 0.960398 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.272108 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.631331 |
| Pedestrian               | 0.093116 |
| Truck                    | 0.415279 |
| Van                      | 0.329863 |
| mAP at 0.5IOU            | 0.565084 |
| Test+Train Data Size     | 1.9 GB   |

## 8. 1% jpg files
Folder: /home/hitansh/compressedCV/TensorFlow/workspace/training_demo/6training1
Results:

| Quality                  | 1        |
|--------------------------|----------|
| classification_loss      | 3.177610 |
| localization_loss        | 1.186399 |
| Bicycle                  | 0.000000 |
| Bike_Bicycle_w/out_human | nan      |
| Bus                      | 0.172128 |
| Ignored                  | nan      |
| Motorbike                | 0.000000 |
| PassengerCar             | 0.556932 |
| Pedestrian               | 0.054088 |
| Truck                    | 0.351855 |
| Van                      | 0.247941 |
| mAP at 0.5IOU            | 0.492406 |
| Test+Train Data Size     | 1.8 GB   |