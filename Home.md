# Welcome to the TensorflowTrainingScript wiki!

To use the script, create a folder with this hierarchy:
 
 
 
![File Structure](https://github.com/robosapien-s/TensorflowTrainingScript/blob/main/docs/images/filestructuretflite.png)
 
(Cat, Dog, and Mouse are example labels, and you can change the name of the label or add more labels (or videos).)

    python Conveter.py -exportDatasetPath "Path to export dataset" -datasetVideoPath "Folder created earlier" -modelExportPath "Path to get export tflite file" -epochs "Ammount of Epochs" -metaData "Should use meta data"
 
Currently, only mp4 videos were tested.

-exportDatasetPath: Can be any path, but you should delete the file created in the directory because it takes up space.
 
-datasetVideoPath: Longer videos can take more time and will take up more space, so be careful.

-modelExportPath: The path to the tflite file
 
-epochs: The number of epochs used

-metaData: Does it use meta data
 
[Help with tensorflow lite](https://www.tensorflow.org/lite/guide)
 
[Help with meta data](https://www.tensorflow.org/lite/convert/metadata#:~:text=TFLite%20model%20with%20metadata%20and%20associated%20files.%20Model,associated%20files%2C%20such%20as%20classification%20label%20files%20)
 
[Help discord server](https://discord.gg/xXSx5QDDW4)

 
