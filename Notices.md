Hi
This file includes the steps performed by Hitansh today (9.1.2020)

1. Renamed the folder images_40 to images_40_bmp_format
This new folder basically has bmp images in 100% quality format, even though the compression algo was applied, the algo didnt work because the save format was jped

Hence, I suggest to treat this as 100% baseline model.

2. Deleting 2 files from record folder:
test_40.record
train_40.record

3. Creating 40% quality jpg images:
```/home/ubuntu/data/images_40```

4. Created new csv files, because original csv files have filenames ending with bmp.
We need filenames ending with jpg, otherwise tfrecords can not be created.
These 2 files are located in ```/home/ubuntu/data/data_original/csv```

5. Creating 40% quality tf records

6. Starting training on 40% data

7. Also creating 30% jpg files in parallel.