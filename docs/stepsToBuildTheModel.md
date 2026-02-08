Task:<br>
Input : Brain MRI image<br>
Output : One of 4 classes<br>

step 1:<br>
    Image properties must be standardized<br>
        &nbsp;&nbsp;&nbsp;&nbsp;Same height & width<br>
        &nbsp;&nbsp;&nbsp;&nbsp;Same number of channels<br>
        &nbsp;&nbsp;&nbsp;&nbsp;Same value scale<br>
Step 2: Train / Validation / Test split (non-negotiable)<br>
Why splitting matters<br>

You want to measure:<br>
<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Learning (train) → model learns<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Generalization (validation) → model selection<br>
    &nbsp;&nbsp;&nbsp;&nbsp;True performance (test) → final judgment<br>


Touch test data only once. else bad<br>


step 1: <b>Understanding Data</b><br>
from BraTS 2020 each patient has 4 MRI scans (T1, T1ce, T2, FLAIR)<br>
1 segmentation mask<br>
<br>
    &nbsp;&nbsp;&nbsp;&nbsp;for now only using FLAIR (lest complex, faster training, best for tumor visibility)<br>
<br>
step 2: <b>Convert 3D -> 2D slices</b><br>
We:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Treat each slice as one image<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Treat each mask slice as the label<br>
Important ideas:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Many slices have no tumor<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Some slices have tumor pixels<br>
You must:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;keep slice and mask aligned<br>
    &nbsp;&nbsp;&nbsp;&nbsp;ignore empty slices or balance them<br>
<br>
step 3: <b>Define the segmentation task</b>
    &nbsp;&nbsp;&nbsp;&nbsp;Binary segmentation:<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 → background<br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 → tumor (any tumor region)<br>
<br>
step 4: <b>Preprocessing</b>
Before training, every slice must be:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Resized to a fixed size (e.g. square)<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Normalized (pixel values scaled consistently)<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Clean (no NaNs, no random noise)<br>
<br>
<br>
step 7: <b>Training the model</b>
Training loop conceptually:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Input MRI slice<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Predict mask<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Compare with true mask<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Update model<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Repeat<br>
Key ideas:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Train slowly<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Watch validation performance<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Stop before overfitting<br>
If validation masks:<br>
    &nbsp;&nbsp;&nbsp;&nbsp;look clean<br>
    &nbsp;&nbsp;&nbsp;&nbsp;align with tumor regions (good)<br> 
<br>
For demo, :<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Original MRI slice<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Ground truth mask<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Predicted mask<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Overlay (MRI + mask)<br>

