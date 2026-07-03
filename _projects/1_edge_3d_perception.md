---
layout: page
title: "Edge 3D Perception"
description: "Real-Time Object Detection with Depth Fusion"
img: assets/img/proj1.png
importance: 1
category: work
---

Developed an end-to-end 3D perception pipeline on an NVIDIA Jetson Orin Nano (8GB), achieving low-latency, on-device spatial AI without cloud dependencies.

### Technical Details & Accomplishments
- **Depth Map Alignment:** Integrated an Orbbec Astra Pro Plus RGB-D camera using the OpenNI SDK to capture and align synchronized color and depth streams.
- **CUDA Acceleration:** Deployed a CUDA-accelerated YOLOv8n (Ultralytics/PyTorch) model, fusing real-time bounding box coordinates with depth maps to extract precise 3D spatial coordinates of detected objects.

---

### Documentations

<div class="row mt-3">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="/assets/img/proj1_doc1.png" title="System Setup" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="/assets/img/proj1_doc2.jpeg" title="Depth Alignment" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row mt-3">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="/assets/img/proj1_doc3.png" title="Object Coordinates" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="/assets/img/proj1_doc4.gif" title="Real-Time Depth Fusion Demo" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

[GitHub Repository](https://github.com/adli-syauqi/edge-3d-perception)
