All the trainings can be viewed by running tensorboard in the appropriate folder (e.g. in /training_demo).
### Most successful trainings so far on the uncompressed images with 300x300 resize:
#### Hyperparams modified:
<table><tr><th>Param</th><th>Value</th></tr><tr><td>batch_size</td><td>64</td></tr><tr><td>initial_learning_rate</td><td>0.01</td></tr><tr><td>decay_steps</td><td>400</td></tr><tr><td>decay_factor</td><td>0.9</td></tr><tr><td>steps</td><td>10000</td></tr><tr><td>augmentation</td><td>random_horizontal_flip,<br>random_vertical_flip,<br>ssd_random_crop<br></td></tr></table>

#### Results:
<table><td>Losses/Loss/classification_loss:</td><td>2.491287</td></tr><tr><td>Losses/Loss/localization_loss:</td><td>1.377769</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Bicycle':</td><td>0.000622</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Bike_Bicycle_w/out_human':</td><td>nan</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Bus':</td><td>0.168632</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Ignored':</td><td>nan</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Motorbike':</td><td>0.000000</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'PassengerCar':</td><td>0.505873</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Pedestrian':</td><td>0.057603</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Truck':</td><td>0.374203</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Van':</td><td>0.233903</td></tr><tr><td>PascalBoxes_Precision/mAP@0.5IOU:</td><td>0.191548</td></tr></table>


#### Hyperparams modified:
<table><tr><th>Param</th><th>Value</th></tr><tr><td>batch_size</td><td>96</td></tr><tr><td>initial_learning_rate</td><td>0.01</td></tr><tr><td>decay_steps</td><td>400</td></tr><tr><td>decay_factor</td><td>0.95</td></tr><tr><td>steps</td><td>15000</td></tr><tr><td>augmentation</td><td>random_horizontal_flip,<br>random_vertical_flip,<br>ssd_random_crop<br></td></tr></table>

#### Results:
<table><td>Losses/Loss/classification_loss:</td><td>2.373892</td></tr><tr><td>Losses/Loss/localization_loss:</td><td>1.309114</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Bicycle':</td><td>0.001560</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Bike_Bicycle_w/out_human':</td><td>nan</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Bus':</td><td>0.237951</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Ignored':</td><td>nan</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Motorbike':</td><td>0.000000</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'PassengerCar':</td><td>0.518853</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Pedestrian':</td><td>0.074584</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Truck':</td><td>0.413099</td></tr><tr><td>PascalBoxes_PerformanceByCategory/AP@0.5IOU/b'Van':</td><td>0.265319</td></tr><tr><td>PascalBoxes_Precision/mAP@0.5IOU:</td><td>0.215909</td></tr></table>

#### Hyperparams modified:
<table><tr><th>Param</th><th>Value</th></tr><tr><td>batch_size</td><td>128</td></tr><tr><td>initial_learning_rate</td><td>0.01</td></tr><tr><td>decay_steps</td><td>400</td></tr><tr><td>decay_factor</td><td>0.95</td></tr><tr><td>steps</td><td>15000</td></tr><tr><td>augmentation</td><td>random_horizontal_flip,<br>random_vertical_flip,<br>random_adjust_brightness,<br>random_adjust_contrast,<br>ssd_random_crop<br></td></tr></table>

#### Results: