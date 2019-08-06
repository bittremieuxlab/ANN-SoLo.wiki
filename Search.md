# ANN-SoLo searching

See the [quickstart](Quickstart) for the minimal information needed to search your data using ANN-SoLo.

An ANN-SoLo search from scratch consists of several steps: selecting a suitable spectral library, building an approximate nearest neighbor (ANN) index to speed up open modification searches, and correctly performing the actual search. Here we will illustrate this based on real data.

## Spectral library preparation

ANN-SoLo requires a spectral library in the .splib format, produced by [SpectraST](http://tools.proteomecenter.org/wiki/index.php?title=Software:SpectraST). SpectraST can be used to convert existing spectral libraries from other file formats or to create a custom spectral library based on your own spectral data. Here we will use a publicly available spectral library, see the SpectraST documentation for more advanced usage.

Specifically, we will use the [MassIVE-KB peptide spectral library](https://massive.ucsd.edu/ProteoSAFe/static/massive-kb-libraries.jsp). This is a human HCD spectral library that is automatically generated from public data in the MassIVE data repository. We will use version 2017/11/27, which contains over 2 million precursors for over 1 million peptides.

1. Download the MassIVE-KB peptide spectral library and unzip the downloaded file. This will give you a spectral library in the .sptxt format.

2. Convert the downloaded .sptxt file to an .splib file using SpectraST.

`spectrast -cNmassivekb_20171127 LIBRARY_CREATION_AUGMENT_LIBRARY_TEST-6eaa852a-download_filtered_sptxt_library-main.sptxt`

    SpectraST started at Tue Mar 13 13:15:16 2018.
    
    Importing spectra from .msp library file...
    ...
    Library file (BINARY) "massivekb_20171127.splib" created.
    Library file (TEXT) "massivekb_20171127.sptxt" created.
    M/Z Index file "massivekb_20171127.spidx" created.
    Peptide Index file "massivekb_20171127.pepidx" created.
    
    Total number of spectra in library: 2148752
    Total number of distinct peptide ions in library: 1756689
    Total number of distinct stripped peptides in library: 1099043
    
    CHARGE            +1: 9981 ; +2: 951771 ; +3: 806723 ; +4: 285299 ; +5: 75072 ; >+5: 19906 ; Unk: 0
    TERMINI           Tryptic: 0 ; Semi-tryptic: 2044819 ; Non-tryptic: 103933
    PROBABILITY       >0.9999: 2148752 ; 0.999-0.9999: 0 ; 0.99-0.999: 0 ; 0.9-0.99: 0 ; <0.9: 0
    NREPS             20+: 0 ; 10-19: 0 ; 4-9: 0 ; 2-3: 0 ; 1: 2148752
    MODIFICATIONS     ,Carbamidomethyl: 1729
                      A,Carbamidomethyl: 26286
                      C,Carbamidomethyl: 10360
                      D,Carbamidomethyl: 24338
                      E,Carbamidomethyl: 30376
                      F,Carbamidomethyl: 14072
                      G,Carbamidomethyl: 32503
                      H,Carbamidomethyl: 15671
                      I,Carbamidomethyl: 17875
                      K,Carbamidomethyl: 22324
                      L,Carbamidomethyl: 35500
                      M,Carbamidomethyl: 6337 ; M,Oxidation: 7597
                      N,Carbamidomethyl: 18394 ; N,Deamidation: 884
                      P,Carbamidomethyl: 30515
                      Q,Carbamidomethyl: 23136 ; Q,Deamidation: 748 ; Q,Pyro_glu: 34602
                      R,Carbamidomethyl: 20732
                      S,Carbamidomethyl: 32789
                      T,Carbamidomethyl: 22121
                      V,Carbamidomethyl: 25167
                      W,Carbamidomethyl: 3555
                      Y,Carbamidomethyl: 11451
                      n,Acetyl: 76748 ; n,Carbamyl: 118875
    
    Total Run Time = 3669 seconds.
    SpectraST finished at Tue Mar 13 14:16:25 2018 without error.

3. ANN-SoLo needs decoy spectra to be able to estimate the FDR. We will use SpectraST to first remove duplicate ions from the spectral library (this is a prerequisite for the SpectraST decoy generation procedure) and then add decoys to the spectral library.

    - Remove duplicate ions.
    
    `spectrast -cAB -cNmassivekb_20171127_unique massivekb_20171127.splib`

        Library file (BINARY) "massivekb_20171127_unique.splib" created.
        Library file (TEXT) "massivekb_20171127_unique.sptxt" created.
        M/Z Index file "massivekb_20171127_unique.spidx" created.
        Peptide Index file "massivekb_20171127_unique.pepidx" created.
        
        Total number of spectra in library: 1504951
        Total number of distinct peptide ions in library: 1504951
        Total number of distinct stripped peptides in library: 954944
        
        CHARGE            +1: 8615 ; +2: 699476 ; +3: 549391 ; +4: 185046 ; +5: 48777 ; >+5: 13646 ; Unk: 0
        TERMINI           Tryptic: 0 ; Semi-tryptic: 1424060 ; Non-tryptic: 80891
        PROBABILITY       >0.9999: 1504951 ; 0.999-0.9999: 0 ; 0.99-0.999: 0 ; 0.9-0.99: 0 ; <0.9: 0
        NREPS             20+: 0 ; 10-19: 17 ; 4-9: 11071 ; 2-3: 171583 ; 1: 1322280
        MODIFICATIONS     C,Carbamidomethyl: 1007
                        D,Carbamidomethyl: 13524
                        E,Carbamidomethyl: 16703
                        H,Carbamidomethyl: 8330
                        K,Carbamidomethyl: 13213
                        M,Oxidation: 6032
                        N,Deamidated: 726
                        Q,Deamidated: 622
                        n,Acetyl: 68981 ; n,Carbamyl: 102583
        
        Total Run Time = 988 seconds.
        SpectraST finished at Tue Mar 13 15:04:09 2018 without error.
    
    - Add decoy spectra. (Note: This will take a pretty long time for such a large spectral library.)
    
    `spectrast -cAD -cc -cy1 -cNmassivekb_20171127_targetdecoy massivekb_20171127_unique.splib`

        SpectraST started at Tue Mar 13 17:13:54 2018.
        Generating DECOY to "massivekb_20171127_unique.splib".
        Generating decoy spectra (shuffle and reposition method)...10%...20%...30%...40%...50%...60%...70%...80%...90%...DONE!
        
        Library file (BINARY) "massivekb_20171127_targetdecoy.splib" created.
        Library file (TEXT) "massivekb_20171127_targetdecoy.sptxt" created.
        M/Z Index file "massivekb_20171127_targetdecoy.spidx" created.
        Peptide Index file "massivekb_20171127_targetdecoy.pepidx" created.
        
        Total number of spectra in library: 3009902
        Total number of distinct peptide ions in library: 3009902
        Total number of distinct stripped peptides in library: 1909888
        
        CHARGE            +1: 17230 ; +2: 1398952 ; +3: 1098782 ; +4: 370092 ; +5: 97554 ; >+5: 27292 ; Unk: 0
        TERMINI           Tryptic: 0 ; Semi-tryptic: 2848120 ; Non-tryptic: 161782
        PROBABILITY       >0.9999: 3009902 ; 0.999-0.9999: 0 ; 0.99-0.999: 0 ; 0.9-0.99: 0 ; <0.9: 0
        NREPS             20+: 0 ; 10-19: 34 ; 4-9: 22142 ; 2-3: 343166 ; 1: 2644560
        MODIFICATIONS     C,Carbamidomethyl: 2014
                        D,Carbamidomethyl: 27048
                        E,Carbamidomethyl: 33406
                        H,Carbamidomethyl: 16660
                        K,Carbamidomethyl: 26426
                        M,Oxidation: 12064
                        N,Deamidated: 1452
                        Q,Deamidated: 1244
                        n,Acetyl: 137962 ; n,Carbamyl: 205166
        
        Total Run Time = 2.236e+04 seconds.
        SpectraST finished at Tue Mar 13 23:26:39 2018 without error.

Now the resulting `massivekb_20171127_targetdecoy.splib` file can be used to search your data with ANN-SoLo.

## ANN-SoLo index

ANN-SoLo uses an ANN index to speed up open modification searching. The first time you run ANN-SoLo with a specific spectral library file appropriate ANN index files will be generated. For subsequent searches the ANN index will be reused, allowing you to very efficiently perform open searches.

An ANN-SoLo index can be reused if the following parameters remain identical:

- `min_mz`
- `max_mz`
- `bin_size`
- `hash_len`
- `num_list`

See the [parameter information](Parameters) for more details on these parameters.

## Run ANN-SoLo

Besides the spectral library file you will also need a spectral data file that contains the query spectra to be identified. ANN-SoLo currently only supports files in the MGF format. You can use various tools, such as [msconvert](http://proteowizard.sourceforge.net/tools/msconvert.html), which is included in [ProteoWizard](http://proteowizard.sourceforge.net/), to convert your spectral data to an MGF file.

Here we will use a file from the [Kim draft human proteome](http://www.nature.com/doifinder/10.1038/nature13302) that has already been converted to an MGF file.

To avoid having to specify multiple command-line arguments instead we will use the following config file that is appropriate for the Kim data set:

    [preprocessing]
    resolution = 4

    min_mz = 101
    max_mz = 1500

    remove_precursor = True
    remove_precursor_tolerance = 0.05

    min_intensity = 0.01

    min_peaks = 10
    min_mz_range = 250

    max_peaks_used = 50
    max_peaks_used_library = 50

    scaling = rank

    [matching]
    precursor_tolerance_mass = 10
    precursor_tolerance_mode = ppm

    precursor_tolerance_mass_open = 500
    precursor_tolerance_mode_open = Da

    fragment_mz_tolerance = 0.05

    allow_peak_shifts = True

    fdr = 0.01

    fdr_tolerance_mass = 0.1
    fdr_tolerance_mode = Da
    fdr_min_group_size = 20

    mode = ann

    [ann]
    bin_size = 0.1
    hash_len = 800

    num_candidates = 1024

    batch_size = 16384

    num_list = 256
    num_probe = 128

These parameters result in a cascade searching using a precursor mass window of 10 ppm during the first stage and a precursor mass window of 500 Da during the second stage. During the second stage of the cascade search the shifted dot product is used for SSM scoring, and GPU-based ANN indexing is used to speed up the open search.

Next, we will run ANN-SoLo:

1. The ANN index is created during this initial ANN-SoLo search.

`ann_solo -c kim2014.ini massivekb_20171127_targetdecoy.splib Adult_Adrenalgland_Gel_Elite_49_f02.mztab.mgf Adult_Adrenalgland_Gel_Elite_49_f02.mztab.mztab`

    2019-08-06 09:42:12,947 [DEBUG/MainProcess] reader.__init__ : Load the spectral library configuration
    2019-08-06 09:42:12,947 [WARNING/MainProcess] reader.__init__ : Missing spectral library configuration file
    2019-08-06 09:42:12,947 [INFO/MainProcess] reader._create_config : Create the spectral library configuration for file massivekb_20171127_targetdecoy.splib
    Library spectra read: 4226826spectra [04:06, 17127.20spectra/s]
    2019-08-06 09:46:21,037 [DEBUG/MainProcess] reader._create_config : Save the spectral library configuration to file massivekb_20171127_targetdecoy_f447fb7.spcfg
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : ANN indexes were created using non-compatible settings
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 1
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 2
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 3
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 4
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 5
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 6
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 7
    2019-08-06 09:47:20,766 [WARNING/MainProcess] spectral_library.__init__ : Missing ANN index for charge 8
    2019-08-06 09:47:20,766 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Add the spectra to the spectral library ANN indexes
    2019-08-06 10:08:44,235 [INFO/MainProcess] spectral_library._create_ann_indexes : Build the spectral library ANN indexes
    2019-08-06 10:08:44,236 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 1
    2019-08-06 10:08:45,245 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 2
    2019-08-06 10:10:37,915 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 3
    2019-08-06 10:10:59,561 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 4
    2019-08-06 10:11:08,442 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 5
    2019-08-06 10:11:12,414 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 6
    2019-08-06 10:11:14,294 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 7
    WARNING clustering 5254 points to 256 centroids: please provide at least 9984 training points
    2019-08-06 10:11:14,560 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Create a new ANN index for charge 8
    WARNING clustering 902 points to 256 centroids: please provide at least 9984 training points
    2019-08-06 10:11:14,643 [DEBUG/MainProcess] spectral_library._create_ann_indexes : Finished creating the spectral library ANN indexes
    2019-08-06 10:11:23,693 [INFO/MainProcess] spectral_library.search : Process file Adult_Adrenalgland_Gel_Elite_49_f02.mgf
    2019-08-06 10:11:23,694 [DEBUG/MainProcess] spectral_library.search : Read all query spectra
    2019-08-06 10:11:31,958 [DEBUG/MainProcess] spectral_library.search : Process all query spectra
    2019-08-06 10:11:31,958 [DEBUG/MainProcess] spectral_library._search_cascade : Identify the query spectra using a standard search (Δm = 10.0 ppm)
    2019-08-06 10:14:23,921 [DEBUG/MainProcess] spectral_library._search_cascade : Filter the spectrum—spectrum matches on FDR (threshold = 0.01)                                                                                                                                  
    2019-08-06 10:14:23,977 [INFO/MainProcess] spectral_library.search : 3587 spectra identified after the standard search
    2019-08-06 10:14:23,979 [DEBUG/MainProcess] spectral_library._search_cascade : Identify the query spectra using an open search (Δm = 500.0 Da)
    2019-08-06 10:14:26,848 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 3
    2019-08-06 10:16:49,860 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 2
    2019-08-06 10:20:08,585 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 4
    2019-08-06 10:21:00,348 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 5
    2019-08-06 10:21:16,273 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 6
    2019-08-06 10:21:18,688 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 7
    2019-08-06 10:21:18,721 [DEBUG/MainProcess] spectral_library._search_cascade : Filter the spectrum—spectrum matches on FDR (threshold = 0.01)
    2019-08-06 10:21:18,967 [INFO/MainProcess] spectral_library.search : 4756 spectra identified after the open search
    2019-08-06 10:21:18,991 [INFO/MainProcess] writer.write_mztab : Save identifications to file Adult_Adrenalgland_Gel_Elite_49_f02.mztab

2. Subsequent searches will re-use the ANN index. For example, this way processing other files in the Kim draft human proteome data set will be very fast.

`ann_solo -c kim2014.ini massivekb_20171127_targetdecoy.splib Adult_Adrenalgland_Gel_Elite_49_f02.mztab.mgf Adult_Adrenalgland_Gel_Elite_49_f02.mztab.mztab`

    2019-08-06 10:34:14,072 [DEBUG/MainProcess] reader.__init__ : Load the spectral library configuration
    2019-08-06 10:34:32,757 [INFO/MainProcess] spectral_library.search : Process file Adult_Adrenalgland_Gel_Elite_49_f02.mgf
    2019-08-06 10:34:32,758 [DEBUG/MainProcess] spectral_library.search : Read all query spectra
    2019-08-06 10:34:40,561 [DEBUG/MainProcess] spectral_library.search : Process all query spectra
    2019-08-06 10:34:40,562 [DEBUG/MainProcess] spectral_library._search_cascade : Identify the query spectra using a standard search (Δm= 10.0 ppm)
    2019-08-06 10:37:37,726 [DEBUG/MainProcess] spectral_library._search_cascade : Filter the spectrum—spectrum matches on FDR (threshold= 0.01)
    2019-08-06 10:37:37,781 [INFO/MainProcess] spectral_library.search : 3587 spectra identified after the standard search
    2019-08-06 10:37:37,783 [DEBUG/MainProcess] spectral_library._search_cascade : Identify the query spectra using an open search (Δm = 500.0 Da)
    2019-08-06 10:37:40,656 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 3
    2019-08-06 10:39:27,505 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 2
    2019-08-06 10:42:00,701 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 4
    2019-08-06 10:42:40,488 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 5
    2019-08-06 10:42:53,440 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 6
    2019-08-06 10:42:54,905 [DEBUG/MainProcess] spectral_library._get_ann_index : Load the ANN index for charge 7
    2019-08-06 10:42:54,938 [DEBUG/MainProcess] spectral_library._search_cascade : Filter the spectrum—spectrum matches on FDR (threshold = 0.01)
    2019-08-06 10:42:55,127 [INFO/MainProcess] spectral_library.search : 4756 spectra identified after the open search
    2019-08-06 10:42:55,152 [INFO/MainProcess] writer.write_mztab : Save identifications to file Adult_Adrenalgland_Gel_Elite_49_f02.mztab
