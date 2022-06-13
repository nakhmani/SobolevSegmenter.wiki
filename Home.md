# Introduction and Acknowledgements


This work is part of the National Alliance for Medical Image Computing (NA-MIC), funded by the National Institutes of Health through the NIH Roadmap for Medical Research through grant U54 EB005149. Information on NA-MIC can be obtained from the NA-MIC website.

Author: Arie Nakhmani, UAB

Contributor: Allen Tannenbaum, Stony Brook

Contact: Arie Nakhmani, <email>nakhmani@gmail.com</email>

![180px-UAB_logo png](https://user-images.githubusercontent.com/3514791/173430841-4a02f057-e866-48c5-931f-af7cac1c7898.jpg)

University of Alabama at Birmingham

<h1 style="color: rgb(0, 0, 0); background: none rgb(255, 255, 255); font-weight: normal; margin: 0px 0px 1em; overflow: hidden; padding-top: 0.5em; padding-bottom: 0.3em; border-bottom: 1px solid rgb(238, 238, 238); font-size: 28.388px; font-family: sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="mw-headline" id="Module_Description">Module Description</span></h1><p style="margin: 0.4em 0px 0.5em; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">This extension implements Sobolev inner product based active contour, using the Chan-Vese energy functional. The segmentation is appropriate for 2D images. Extensions are being made now to the 3D case and will be available in the near future. The parametric contour is generally smooth, and able to capture concavities.</p><h1 style="color: rgb(0, 0, 0); background: none rgb(255, 255, 255); font-weight: normal; margin: 0px 0px 1em; overflow: hidden; padding-top: 0.5em; padding-bottom: 0.3em; border-bottom: 1px solid rgb(238, 238, 238); font-size: 28.388px; font-family: sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="mw-headline" id="Use_Cases">Use Cases</span></h1><p style="margin: 0.4em 0px 0.5em; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The Sobolev segmenter is a general image segmenter, and it can be used with any type of data, as explained in the tutorial.</p><h1 style="color: rgb(0, 0, 0); background: none rgb(255, 255, 255); font-weight: normal; margin: 0px 0px 1em; overflow: hidden; padding-top: 0.5em; padding-bottom: 0.3em; border-bottom: 1px solid rgb(238, 238, 238); font-size: 28.388px; font-family: sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="mw-headline" id="Tutorials">Tutorials</span></h1><p style="margin: 0.4em 0px 0.5em; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The 2D image segmentation:</p><ol style="margin: 0.3em 0px 0.5em 3.2em; padding: 0px; list-style-image: none; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="margin-bottom: 0.1em;">Load the image (input volume):<span> </span><a href="https://www.slicer.org/wiki/File:DICOM_example.jpg" class="image" style="text-decoration: none; color: rgb(0, 43, 184); background: none;"><img alt="DICOM example.jpg" src="https://www.slicer.org/w/img_auth.php/thumb/c/cb/DICOM_example.jpg/200px-DICOM_example.jpg" decoding="async" width="200" height="200" srcset="/w/img_auth.php/thumb/c/cb/DICOM_example.jpg/300px-DICOM_example.jpg 1.5x, /w/img_auth.php/thumb/c/cb/DICOM_example.jpg/400px-DICOM_example.jpg 2x" data-file-width="576" data-file-height="576" style="border: 0px; vertical-align: middle;"></a></li><li style="margin-bottom: 0.1em;">Use built in editor to select a single initial mask (or load a binary mask file):<span> </span><a href="https://www.slicer.org/wiki/File:Mask_example.jpg" class="image" style="text-decoration: none; color: rgb(0, 43, 184); background: none;"><img alt="Mask example.jpg" src="https://www.slicer.org/w/img_auth.php/thumb/f/ff/Mask_example.jpg/200px-Mask_example.jpg" decoding="async" width="200" height="231" srcset="/w/img_auth.php/f/ff/Mask_example.jpg 1.5x" data-file-width="267" data-file-height="309" style="border: 0px; vertical-align: middle;"></a></li><li style="margin-bottom: 0.1em;">Select Segmenation-&gt;SobolevSegmenter module</li><li style="margin-bottom: 0.1em;">Choose the Input Volume and the Initial Mask accordingly. Create a new volume for the Output Volume.</li><li style="margin-bottom: 0.1em;">Press Apply button.</li><li style="margin-bottom: 0.1em;">After a few second the following output volume should appear:<span> </span><a href="https://www.slicer.org/wiki/File:Output_example.png" class="image" style="text-decoration: none; color: rgb(0, 43, 184); background: none;"><img alt="Output example.png" src="https://www.slicer.org/w/img_auth.php/thumb/0/01/Output_example.png/200px-Output_example.png" decoding="async" width="200" height="235" srcset="/w/img_auth.php/0/01/Output_example.png 1.5x" data-file-width="265" data-file-height="311" style="border: 0px; vertical-align: middle;"></a></li></ol><p style="margin: 0.4em 0px 0.5em; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The 3D volume segmentation tutorial:<span> </span><a rel="nofollow" class="external autonumber" href="http://www.slicer.org/w/img_auth.php/f/f7/Sobolev.mp4" style="text-decoration: none; color: rgb(51, 102, 187); background: linear-gradient(transparent, transparent) right center no-repeat, url(&quot;data:image/svg+xml,%3Csvg xmlns=%22http://www.w3.org/2000/svg%22 width=%2213%22 height=%2213%22%3E %3Cpath fill=%22%2336b%22 d=%22M5.002 1.01h7v7l-2-2-3 2v-1l3-2.25 1 1V2.01h-3.75l1 1-2.25 3h-1l2-3z%22/%3E %3Cpath fill=%22%2336b%22 d=%22M7.002 3.01h-5v8h8v-5h-1v4h-6v-6h4z%22/%3E %3Cpath fill=%22%2315a5ea%22 d=%22M4.082 5.51c0-.621.621-.621.621-.621 1.864.621 3.107 1.864 3.728 3.728 0 0 0 .621-.62.621-1.245-1.864-1.866-2.485-3.73-3.728z%22/%3E %3C/svg%3E&quot;); padding-right: 13px;">[1]</a></p><h1 style="color: rgb(0, 0, 0); background: none rgb(255, 255, 255); font-weight: normal; margin: 0px 0px 1em; overflow: hidden; padding-top: 0.5em; padding-bottom: 0.3em; border-bottom: 1px solid rgb(238, 238, 238); font-size: 28.388px; font-family: sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="mw-headline" id="Panels_and_their_use">Panels and their use</span></h1><p style="margin: 0.4em 0px 0.5em; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The module has the following panel:</p><p style="margin: 0.4em 0px 0.5em; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://www.slicer.org/wiki/File:Sobolev_panel.png" class="image" style="text-decoration: none; color: rgb(0, 43, 184); background: none;"><img alt="Sobolev panel.png" src="https://www.slicer.org/w/img_auth.php/a/a0/Sobolev_panel.png" decoding="async" width="576" height="358" data-file-width="576" data-file-height="358" style="border: 0px; vertical-align: middle; margin: 0px;"></a></p><p style="margin: 0.4em 0px 0.5em; color: rgb(0, 0, 0); font-family: sans-serif; font-size: 15.1px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">The IO section of this panel defines two input images (data and initial mask) and one output image (final mask). The algorithm has three parameters: self-explanatory number of iterations and contour evolution step size. In addition, the parameter lambda chooses the smoothness of the contour (smoothing kernel width).</p><!--EndFragment-->
</body>
</html>Introduction and Acknowledgements
This work is part of the National Alliance for Medical Image Computing (NA-MIC), funded by the National Institutes of Health through the NIH Roadmap for Medical Research through grant U54 EB005149. Information on NA-MIC can be obtained from the [NA-MIC website](http://www.na-mic.org/).
Author: Arie Nakhmani, UAB
Contributor1: Allen Tannenbaum, UAB
Contact: Arie Nakhmani, <email>nakhmani@gmail.com</email>

University of Alabama at Birmingham  
Module Description
This extension implements Sobolev inner product based active contour, using the Chan-Vese energy functional. The segmentation is appropriate for 2D images. Extensions are being made now to the 3D case and will be available in the near future. The parametric contour is generally smooth, and able to capture concavities.

Use Cases
The Sobolev segmenter is a general image segmenter, and it can be used with any type of data, as explained in the tutorial.

Tutorials
The 2D image segmentation:

Load the image (input volume): DICOM example.jpg
Use built in editor to select a single initial mask (or load a binary mask file): Mask example.jpg
Select Segmenation->SobolevSegmenter module
Choose the Input Volume and the Initial Mask accordingly. Create a new volume for the Output Volume.
Press Apply button.
After a few second the following output volume should appear: Output example.png
The 3D volume segmentation tutorial: [[1]](http://www.slicer.org/w/img_auth.php/f/f7/Sobolev.mp4)

Panels and their use
The module has the following panel:

Sobolev panel.png

The IO section of this panel defines two input images (data and initial mask) and one output image (final mask). The algorithm has three parameters: self-explanatory number of iterations and contour evolution step size. In addition, the parameter lambda chooses the smoothness of the contour (smoothing kernel width).































