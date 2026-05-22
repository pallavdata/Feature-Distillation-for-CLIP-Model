I used CLIP ViT-B/32 model for distillation.

CLIP as a Teacher

As CLIP output 512 dim matrix we are redusing it to 128 dim by a bridge (DimensionReducer)

I used a MobileNet_V3_Small model and its pretrained weights to mimic the encoded matrix CLIP provided

MobileNet V3 Small as a Student

<img src="/output.png" alt="comparision">

