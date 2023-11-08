
NWAY Cell Matching overview: 

Repo at: https://github.com/AllenInstitute/ophys_nway_matching 

[See page 38 in the ophys processing white paper](https://brainmapportal-live-4cc80a57cd6e400d854-f7fdcae.divio-media.net/filer_public/4e/be/4ebe2911-bd38-4230-86c8-01a86cfd758e/visual_behavior_2p_technical_whitepaper.pdf) for a description of the steps of the algorithm. 

Jerome Lecoq and Carter Peene have experience running the code outside of LIMS on non-Allen produced data. 

Schemas: 

The full schema definition can be found here: https://github.com/AllenInstitute/ophys_nway_matching/blob/main/src/nway/schemas.py 

The main input schema for the module is NwayMatchingSchema. One can understand the full schema by starting from this point and following the inheritance and subschemas defined within NwayMatchingSchema. The module follows the same --input_json, --output_json call like the argschema modules in ophys_etl_pipelines. 

The “OnPrem” in some of the schemas can be ignored as there is no requirement that the data be onprem if the inputs are formatted as the schemas expect them. The only specific on-prem input is `substitute_max_for_avg` which attempts to replace the average projection with the max using assumptions about how data is processed on LIMS and the location of files on isilon. Changing the type of projection image used should instead be done at creation of the input json. We’ll describe the minimal inputs to the schemas and the upstream processes they come from. 

Below we document what a minimal schema would look like. The descriptions here are now duplicated in the NWAY cell matching code base. 

Input Schema: 
- “output_directory”: Where to write all outputs 
- “experiment_containers”: Despite the name, only one container is ever processed in this module. No metadata on the container is provided or used. 
  - “ophys_experiments”: List of dictionaries containing ophys_experiment data and metadata. 
    - “id”: unique experiment id
    - “stimulus_name”: Unused except for in diagnostic plots for labeling of the plots. Unsure how useful this would be in diagnosing any issues. 
    - “ophys_average_intensity_projection_image”: path to a projection image of the ophys movie. Nominally this is output by the suite2p_registration module though one could construct and use a projection of the Denoised movie or any other kind of projection image if desired. The image format is a one channel, unit8 PNG file. See this [code for and example calculating projections](https://github.com/AllenInstitute/ophys_etl_pipelines/blob/57423ba6be6449aa5d736eabf00df1479b80fac6/src/ophys_etl/utils/video_utils.py#L391) and [this code for how the raw projections are normalized](https://github.com/AllenInstitute/ophys_etl_pipelines/blob/57423ba6be6449aa5d736eabf00df1479b80fac6/src/ophys_etl/utils/array_utils.py#L92). The python module PIL.Image is used to write the PNG file in suite2p_registration.
    - “cell_rois”: List of dicts defining the ROIs detected in the image. These are produced and formatted similarly to the segment_postprocess module in ophys_etl.
      - “id”: unique identifier of the ROI. This id must be at least unique across the container. The segment_postprocess module does not produce unique ids sufficient for this purpose. For the LIMS on prem processing this id is the unique identifier in the ROI table in the LIMS database.
      - “x”: lowest x pixel coordinate of the ROI. Zero indexed.
      - “y”: lowest y pixel coordinate of the ROI. Zero indexed.
      - “z”: Unused in processing however a value needs to be set here. Most processing I’ve seen uses 0.
      - “width": max width of the ROI mask.
      - “height”: max height of the ROI mask.
      - “valid”: True if the ROI has no processing flags/exclusion labels set from previous processing. Unused in this module. Any cuts on on the set of ROIs (if desired) should be applied while creating this input json.
      - “mask_matrix”: list of lists of Booleans specifying the 2-D mask of the individual ROI. This 2-D array plus the x, y location specifies where the ROI is placed in the image. 

Output Schema: 

- “nway_matches”: List of lists containing ROI ids of the matched ROIs. Each “match list” is the set of ROIs matched into a single “cell”. ROIs not matched are listed as a single value in their “match list”. 
- “pairwise_results”: List of dicts giving the full image transform and full details on the individual matches for each experiment pair.
  - “fixed_experiment”: experiment_id of the reference experiment in the pair which is not transformed.
  - “moving_experiment”: experiment_id of the experiment that the image transform is applied to.
  - “transform”: Full definition of the transform applied to the “moving_experiment”. See the code in [transforms.py](https://github.com/AllenInstitute/ophys_nway_matching/blob/f78af709696549be1b126bc7b7dd26ba1ff30a07/src/nway/transforms.py#L243) in the NWAY repo for full details.
    - “best_resgistration”: List of cv2 transforms applied to produce the best registration.
    - “properties”: Estimated values of the transformation matrix representing the above “best_registration”. Follows standard matrix/affine transform definitions.
      - “scale”: List of floats for the scaling of the moving frame image.
      - “shear”: float value of the shear
      - “rotation”: float value of the ration applied (should be in radians).
      - “translation”: list of float translation amounts in pixels.
    - “matrix”: list of floats describing the estimated 2-D transformation matrix.
    - “transform_type”: name of the transform type used. See [here](https://github.com/AllenInstitute/ophys_nway_matching/blob/f78af709696549be1b126bc7b7dd26ba1ff30a07/src/nway/transforms.py#L243) for full list.
  - “matches”: List of dicts describing each ROI match between the two experiments.
    - “fixed”: ROI id from “fixed_experiment”
    - “moving”: ROI id from “moving_experiment”
    - “distance”: unitless distance. Ratio of the Euclidian distance in pixels divided by the maximum allowed matching distance.
    - “iou”: Ratio of the intersection of the two ROI masks to their Union.
    - “cost”: value of the cost function. https://github.com/AllenInstitute/ophys_nway_matching/blob/f78af709696549be1b126bc7b7dd26ba1ff30a07/src/nway/pairwise_matching.py#L247 
  - “rejected”: List of dicts describing each ROI match between the two experiments that was rejected due to a distance larger than `max_dist`.
    - Same "matches" schema as above.
  - “unmatched”:
    - “fixed”: List of ids from the “fixed_experiment” that were not matched.
    - “moving”: List of ids from the “moving_experiment” that were not matched.
- “nway_match_fraction_plot”: path to png file summarizing the fraction of matched ROIs between each experiment pair.
- “nway_warp_overlay_plot”: path to png file showing the overlay of the two projection images from each pair after registration.
- "nway_warp_summary_plot": Summary of the image registration showing moving, fixed, the moving image after registration and the overlay with [SSIM value](https://en.wikipedia.org/wiki/Structural_similarity). 

LIMS Processing 

In case it is needed, we can provide some context on the usage of the OPHYS_CELL_MATCHING_QUEUE on LIMS and some of its quirks. The NWAY queue is run every time an experiment is added to a container. This causes a few issues. 

Firstly, the module can only process a minimum of two experiments so expect the first time a container is run to fail. 

Second, the default LIMS queue cannot change the “cell_ specimen” that a ROI has been matched into. This means that as more data is added and the optimal matches change, they are not stored into the LIMS database. To fix this, you must submit the container to the queue OPHYS_CELL_MATCHING_REMAP_SPECIMENS_QUEUE to force an update of the associated ROIs. Submit the container to this queue once all experiments have been added.