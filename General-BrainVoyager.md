Default BV settings are assumed unless otherwise specified.

## Codes ##
MATLAB code examples assume a distribution of [NeuroElf](http://neuroelf.net "http://neuroelf.net") is installed and added to the path. Codes were mostly tested with NeuroElf v09c or v10_5153 in MATLAB 2013b or 2016a.

## GPU ##
If GPU is sufficiently powerful, consider using GPU acceleration for Sinc interpolation and Sigma filters in BV: `Preferences-Speed-GPU-based parallel OpenCL Routines`, tends to result in huge speed increase. Depending on GPU different implementations may result in varying speeds, try different options and test speed via "Test" button in left hand menu (BV provides speed parameters in test). Others have had issues with GPU Sinc interpolations resulting in large errors, personally have never had any problems with GPU accelerated Sinc interpolation or Sigma filtering.

## CPU ##
For certain processes BV can be very CPU intensive, on machines with a larger number of CPUs it is recommended to limit the number of Threads available to BV (e.g. 10 of 12 threads), preventing freezing of the system during processing: `Preferences-Speed-Set number of threads`

## Interpolations ##
Unless otherwise specified or there are system limitations, interpolations are best performed with Sinc and R=3.

## File formats ##
Many BV files are text files with extension specific details, hence they can be opened in a text editor and modified where needed. I highly recommend [Atom](https://atom.io/, "https://atom.io/") for all your text editor needs.

## File naming ##
BV automatically saves a number of file formats with standardized name conventions containing processing steps, this is good practice to adopt for manual edits as well, especially for VMR editing. Naming could, for example, be adjusted as such: `M1S1_UNI_MASKED_IntAdj_PEELED_ContrOpt_CerebRem.vmr` indicates the originally created UNI VMR of Subject 1 from Session 1 has been masked, intensity adjusted, the brain peeled, its contrast was optimized, and the cerebellum removed. Aside from keeping track of processing steps this allows easy recovery of previous file versions while in processing. After project completion intermediate files can be removed to save space, but best to always keep original DICOMs (or other image file format) as well as the first VMR created from these, in this case `M1S1_UNI.vmr`.

## VMRs ##
In general any processing in BV volume space works best when brains are ACPC transformed, independent of whether or not images are later placed in a common reference space.

## VMR file Properties ##
BV sometimes removes the, before then, correct VMR properties from files after certain transformations (e.g. bridge removal). Always check if new or save-as VMRs have the correct data `File - VMR Properties`; if, for example, resolution or reference space is incorrect this may cause irrational errors down the line. A Possible implementation to correct the VMR properties data can be found in Misc BV Codes [*under development*].

## VTC bounding boxes ##
To prevent potential errors down the functional processing pipeline, VTC bounding boxes should all be of the same size. One possible approach to this is scripting the creation of VTCs with Nearest neighbor interpolation making use of a preselected minimum intensity value for voxel detection and check the minimum bounding box across runs; especially relevant for multi-session data! See VTC page [*under development*] for possible implementation of such estimation.

## Slice scan time table ##
Due to an error in many EPI sequences from CMMR which were implemented at Scannexus, the slice scan acquisition times in the __first volume of each run are incorrect__! BV from 2.8.4.2645 onward checks consistency of first and second volume tables and in case of inconsistency adopts the second volume's slice table; older versions always adopted the first volume table.

If older versions of BV are used, create a mock first-volume FMR from the second volume of the respective run only; have to rename the second DICOM as if it is the first one to trick BV, preferably do so in separate (sub-) folder. Accordingly open the mock FMR in a text editor and find the "SliceTimingTableSize: " marker; copy all the slice scan acquisition times below that and check if the number of times matches the number printed above, e.g. "SliceTimingTableSize: 60" are 60 slices. Replace the times in your full/original run FMR file with the mock FMR times and save. In BV, open the main run FMR and check if the table is correct now: `Analysis - FMR Data Preprocessing - Advanced >> - Slice scan time correction sub-window - Options...`, the popup window displays the slice scan order, which should match the timing from your second volume. Make sure to use the table during slice scan time acquisition correction, which is normally selected by default.