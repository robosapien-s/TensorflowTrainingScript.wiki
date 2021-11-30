# Welcome to the TensorflowTrainingScript wiki!

To use the script, create a folder with this hierarchy:



![File Structure](https://github.com/robosapien-s/TensorflowTrainingScript/blob/main/docs/images/filestructuretflite.png)

(Cat, Dog, and Mouse are example labels, and you can change the name or add as labels (or videos) many as you want.)

    python Conveter.py -exportDatasetPath "Path to export dataset" -datasetVideoPath "Folder created earlier" -modelExportPath "Path to get export tflite file" -epochs "Ammount of Epochs" -metaData "Should use meta data"

Currently, only mp4 videos were tested.