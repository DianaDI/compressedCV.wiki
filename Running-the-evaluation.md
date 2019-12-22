In order to get fast evaluation results, you need to do the following steps:

1. Specify in the model .config file number of examples to run evaluation on:

`eval_config: {
  num_examples: 11159
}`

`num_examples`- the number of examples in a test tfrecord file.

2. Specify parameters in the `eval_input_reader` section of the .config file.

3. Run the following command from the /training_demo dir:

`python ~/TensorFlow/models/research/object_detection/legacy/eval.py --logtostderr --pipeline_config_path=training/ssd_inception_v2_coco.config --checkpoint_dir=training/ --eval_dir=training/`

4. See the results in the stdout.

5. See the results in the tensorboard by running the following command:

`tensorboard --logdir=training`

