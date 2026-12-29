<h2>TensorFlow-FlexUNet-Image-Segmentation-Combined-Crack (2026/12/29)</h2>
Toshiyuki Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Combined-Crack </b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and the following Kaggle dataset
<br><br>
<a href="https://www.kaggle.com/datasets/aryanbadiee/combinedcrack">
<b>CombinedCrack</b>
</a> <br>
<b>Over 1,000 images with annotated masks for crack segmentation tasks</b><br>
by Aryan Badiee and 1 collaborator.
<br><br>
<hr>
<b>Actual Image Segmentation for Combined-Crack Images</b><br>
As shown below, the inferred masks resemble the ground-truth masks. <br>
<br>
<table>
<tr>
<th width="320" height="auto">Input: image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/004.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/004.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/004.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/11240-10.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/11240-10.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/11240-10.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/11301-2.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/11301-2.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/11301-2.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1. Dataset Citation</h3>
The dataset used here was taken from the following Kaggle:<br><br>
<a href="https://www.kaggle.com/datasets/aryanbadiee/combinedcrack">
<b>CombinedCrack</b>
</a> <br>
<b>Over 1,000 images with annotated masks for crack segmentation tasks</b><br>
by Aryan Badiee and 1 collaborator.
<br><br>
The following explanation was taken from the website above.
<br><br>
<b>About Dataset</b><br>
Over 1,000 images with annotated masks on asphalt, tile, etc.
<br>
A combination of the following datasets:<br>
<ul>
<li>
Crack500
</li>
<li>
CrackForest (by <a href="https://github.com/cuilimeng/CrackForest-dataset">@cuilimeng</a>)
</li>
<li>
DeepCrack (by <a href="https://github.com/yhlleo/DeepCrack">@yhlleo</a>)
</li>
<li>
Own dataset (by <a href="https://www.kaggle.com/arminta1382">Armin Talebi</a>)
</li>
</ul>
This dataset is organized for training, validation, and testing image segmentation models. It includes the following folders:
<br>
<pre>
./CombinedCrack
  ├─test
  │  ├─Images
  │  └─Masks
  ├─train
  │  ├─Images
  │  └─Masks
  └─val
     ├─Images
     └─Masks
</pre>
<br>
<b>File Format</b><br>
Images: Stored in JPG format.<br>
Masks: Stored in PNG format, where each mask corresponds to a pixel-wise annotation of the associated image.
<br><br>
<b>License</b><br>
<a href="https://www.mit.edu/~amini/LICENSE.md">MIT</a>
<br>
<br>
<h3>
2. Combined-Crack ImageMask Dataset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this Combined-Crack Segmentation model,
 please download the dataset from
<a href="https://www.kaggle.com/datasets/piyushsamant11/pidata-new-names/data">
<b>Lung CT nodule/ Lesion Segmenbtation</b>
</a>. and put it under the <b>./dataset</b> folder.
<br>
<pre>
./dataset
└─Combined-Crack
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
         ├─images
         └─masks
</pre>
<br>
<b>Combined-Crack Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Combined-Crack/Combined-Crack_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images in the training and valid datasets is not so large to use for the
 training set of our segmentation model.
<br><br>
<h3>2.2 Train Sample Images and Masks</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorFlowFlexUNet Model
</h3>
 We trained the Combined-Crack TensorFlowFlexUNet model using the following
<a href="./projects/TensorFlowFlexUNet/Combined-Crack/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Combined-Crack and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
; You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 512
image_height   = 512
image_channels = 3
num_classes    = 2
base_filters   = 16
base_kernels   = (11,11)
num_layers     = 8
dropout_rate   = 0.03
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_focal_dice_loss" and <a href="./src/dice_coef_multiclass.py">"dice_coef_hybrid"</a>.<br>
<pre>
[model]
loss           = "categorical_focal_dice_loss"
metrics        = ["dice_coef_hybrid"]
hybrid_alpha   = 1.6
hybrid_beta    = 0.4
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled the learning_rate_reducer callback and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.4
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified RGB color map dict for Combined-Crack 2 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
; Combined-Crack RGB color map dict for 1+1 classes.
;      Background: black,  Crack:white
rgb_map = {(0,0,0):0,(255,255,255):1,}
</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br> 
<!--
As shown below, early in the model training, the predicted masks from our FlexUNet segmentation model showed 
discouraging results.
 However, as training progressed through the epochs, the predictions gradually improved. 
 <br> 
<br>
-->
<b>Epoch_change_inference output at starting (epoch 1,2,3,4)</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 15,16,17,18)</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (epoch 32,33,34,35)</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was stopped at epoch 35 by EarlyStoppingCallback.<br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/train_console_output_at_epoch35.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Combined-Crack/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Combined-Crack/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Combined-Crack</b> folder,
and run the following bat file to evaluate the TensorFlowUNet model for Combined-Crack.<br>
<pre>
>./2.evaluate.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/evaluate_console_output_at_epoch35.png" width="1024" height="auto">
<br><br>Image-Segmentation-Combined-Crack

<a href="./projects/TensorFlowFlexUNet/Combined-Crack/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_focal_dice_loss) on this Combined-Crack/test was low, and dice_coef_hybrid was high, as shown below.
<br>
<pre>
categorical_focal_dice_loss,0.0549
dice_coef_hybrid,0.9233
</pre>
<br>
<h3>
5. Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Combined-Crack</b> folder
and run the following bat file to infer segmentation regions for images using the trained TensorFlowUNet model for Combined-Crack.<br>
<pre>
>./3.infer.bat
</pre>
This runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Combined-Crack/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Combined-Crack Images</b><br>
As shown below, the inferred masks look similar to the ground truth masks.<br>
<br>
<table>
<tr>
<th width="320" height="auto">Image</th>
<th width="320" height="auto">Mask (ground_truth)</th>
<th width="320" height="auto">Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/11222-1.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/11222-1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/11222-1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/11231-1.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/11231-1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/11231-1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/20160222_164000.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/20160222_164000.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/20160222_164000.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/11309-1.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/11309-1.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/11309-1.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/img_1729.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/img_1729.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/img_1729.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/images/img_6179.jpg" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test/masks/img_6179.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Combined-Crack/mini_test_output/img_6179.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. TensorFlow-FlexUNet-Tiled-Image-Segmentation-Concrete-Crack</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Concrete-Crack">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Concrete-Crack
</a>
<br>
<br>
<b>2. Multi-temporal crack segmentation in concrete structures using deep learning approaches</b><br>
Said Harb, Pedro Achanccaray, Mehdi Maboudi, Markus Gerke<br>
<a href="https://arxiv.org/pdf/2411.04620">https://arxiv.org/pdf/2411.04620</a>
<br>
<br>
<b>3. An efficient semantic segmentation method for road crack based on EGA-UNet</b><br>
Li Yang, Jingwei Deng, Hailong Duan & Chenchen Yang <br>
<a href="https://www.nature.com/articles/s41598-025-01983-3">https://www.nature.com/articles/s41598-025-01983-3<</a>
<br>
<br>
<b>4. EfficientCrackNet: A Lightweight Model for Crack Segmentation</b><br>
Abid Hasan Zim, Aquib Iqbal, Zaid Al-Huda, Asad Malik, Minoru Kuribayash<br>
<a href="https://arxiv.org/pdf/2409.18099">https://arxiv.org/pdf/2409.18099</a>
<br>
<br>
<b>5. Fine-grained crack segmentation for high-resolution images via a multiscale cascaded network</b><br>
Honghu Chu, Pang-jo Chun<br>
<a href="https://onlinelibrary.wiley.com/doi/full/10.1111/mice.13111">https://onlinelibrary.wiley.com/doi/full/10.1111/mice.13111</a>
<br>
<br>
<b>6. TensorFlow-FlexUNet-Image-Segmentation-Crack</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Crack">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Crack
</a>
<br>
<br>
<b>7. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br><br>
