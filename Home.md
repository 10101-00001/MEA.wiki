# Assessment of body motions using Motion Energy Analysis – Instructions for MATLAB© scripts

Dr. phil. Uwe Altmann and Désirée Thielemann
Jena University Hospital
Institute of Psychosocial Medicine and Psychotherapy
Stoystr. 3
07740 Jena, Germany
Email: uwe.altmann@med.uni-jena.de or desiree.thielemann@med.uni-jena.de 
Jena, Germany, 2018-01-05

## 1	Background
Motion Energy Analysis (MEA) is a computerized method to automatically assess body motions of videotaped individuals. This computer vision method has been applied to assess body movements in many research areas. For example, correlations between body motions and severity of negative symptoms in patients with schizophrenia (Kupper, Ramseyer, Hoffmann, Kalbermatten, & Tschacher, 2010; Kupper, Ramseyer, Hoffmann, & Tschacher, 2015) or between politicians’ movement patterns and their personalities (Koppensteiner & Grammer, 2010) have been reported. Furthermore, synchronisation of body motions assessed with MEA has been examined in positive versus negative situations in children interactions (Altmann, 2010, 2011, 2013) and adult interactions (Paxton & Dale, 2012; Tschacher, Rees, & Ramseyer, 2014). MEA has also been applied to analyse the nonverbal behaviour in a psychotherapeutic context via studying the synchronisation of motions in patient-psychotherapist interactions (Galbusera, Finn, & Fuchs, 2016; Ramseyer, 2011; Ramseyer & Tschacher, 2011, 2014). Furthermore, the synchronisation of voice and body motion in mother-new born baby interactions (Watanabe, 1983), teacher-learning group interactions (Katsumata, Ogawa, & Komori, 2009), and in courtship communication (Grammer, Honda, Juette, & Schmitt, 1999) have been examined using motion energy time series (METS). Moreover, MEA is commonly used in human-machine interactions, whereby robots use MEA to perceive human motions, gestures etc. (Bobick, 1997; Boehme et al., 1998).

Starting from the point that motion behaviour of two persons is recorded using a digital video, the attached MATLAB© scripts assess their body motions. A detailed explanation is given by Altmann (2013) (in German) and Altmann et al. (2018) (in English). The attached MATLAB© scripts regarding MEA were written and developed by Uwe Altmann. In an ongoing project of the Institute of Psychosocial Medicine and Psychotherapy (Jena, Germany), the scripts were extended by Désirée Thielemann so that pre-processing steps (e.g. smoothing) and sub-routines of time series analysis run with one script. Furthermore scripts for easier data handling were added (e.g. graphical user interface for the selection of regions of interest). You can apply the attached scripts on your own data. 
## 2	Instructions for Motion Energy Analysis
### 2.1	Convert Video file to a format that is supported by MATLAB© routine VideoReader (e.g., .AVI)
### 2.2	Mark Region-of-interest (ROI) with function MEA_ROI_freehand_v03.m
-	Input parameters are
o	workingDir = Please specify working directory (if not, a pop-up menu appears where you have to choose the directory)
o	frame_no = Please specify frame number which is displayed for drawing ROI (default is frame 3000 = minute 2)
-	Run script and draw ROI
o	ROIs in this script are defined as
	1st: patient body
	2nd: therapist body
	3rd: patient head
	4th: therapist head
o	Additionally there are 4 Background ROIs specify to filter video errors (highlighted at the picture where ROIs have to be drawn)
	Only two are used  lower background ROI are used if the persons are situated in the upper area of the video, upper background ROI are used if the persons are situated in the lower area of the video (default is upper background ROIs, lower ones are only used if the ROIs drawn are overlapping with the upper background ROI)
-	After drawing ROIs a file is saved where the 4 person-centered ROIs and two background ROIs are stored
### 2.3	Run motion energy analysis with function motion_energy_analysis.m
-	Input parameters are
o	videoNames = Please specify the name of the video that has to be analyzed (Note, that also the ROI-file of this video has to be stored in the same folder)
o	cut_off = Please specify cut-off for meaningful pixel change intensity (default is 15)
	you can also determine the cut-off for your videos empirically by using the functions MEA_cut.m and check_for_cut_off.m (see below)
o	numberFrames = Please specify number of frames that have to be analyzed (default is 22501 frame = 15 min with 25fps + 1 frame)
-	Output of the function is a .txt file containing the motion energy values for the video sequence in 6 columns
o	1st: patient body
o	2nd: therapist body
o	3rd: background ROI 1
o	4th: background ROI 2
o	5th: patient head
o	6th: therapist head
### 2.4	Determine cut-off for meaningful pixel intensity changes empirically Function MEA_cut_off.m
-	Input parameters are
o	workingDir = Please specify working directory (if not, a pop-up menu appears where you have to choose the directory)
o	numberFrames = Please specify number of frames that have to be analyzed (default is 15000 frame = 10 min with 25fps)
-	Please check video suitability before applying MEA_cut_off.m:
o	first draw ROI as described in 2.2
o	run function check_video_for_cutoff.m
	Input parameter:
•	videoNames: Please specifiy video name
o	function displays if video is suitable for cut-off estimation
o	suitability is dependent on the location of the person-centered ROI – they should not overlap with the pixels used for cut-off estimation
-	Output of the function MEA_cut_off.m is a file containing the 95% quantile and the 99% quantile of pixel intensity changes
-	We recommend to use the 99% quantile as cut-off for MEA

### 2.5	Preprocessing of ME time series
-	Standardization: due to the fact that the size of the ROI can be stored, a standardization with the ROI-size is possible
o	By using the function standardize_ROIsize.m the ME time series is divided by its ROI size and multiplied by 100
o	Output: .txt file containing 6 columns (like the not standardized time series), values can range between 0 and 100  0 means that 0% of the ROI is activated, 100 means that 100% of the ROI are activated
-	Correcting video errors: function filter_video_errors_in_TS.m
o	Errors are characterized by "strong and short jumps"
o	IMPORTANT: We recommend a linear tranformation using the function  standardize_ROIsize.m before running this function (the result is  that 0 = no motion and 100 = 100% of ROI was activated). Using this  function before, here a cutoff=25 means 25% of ROI
o	Input parameters:
	TS_old = Please specify old time series (standardized)
	handle_as_split_screen_video = boolean (true / false) which indicate that the corresponding video of the given time series is a split screen, 
•	if no split screen, values of patient AND therapist are set to missing value if an error occurred
•	if it is a split screen video, then only for one  person the value is set to missing if an error occurred 
	cut_off_background = if the amount of background ROI is lager then this cut-off, then we expect a video error and set the time series values to missing value (normally, in the background ROI is no activity resp. all  values are zero for such ROI)  default is 5
	cut_off_body = we computed the change from t to t+1. if the amount of change at one time point is larger than this cutoff value, then the time series of BODY movements is set to missing at this time point. default is 15
	cut_off_head = we computed the change from t to t+1. if the amount of  change at one time point is larger than this cut-off value, then the time series of HEAD movements is set to missing at this time point.  default is 25
o	Output parameters
	TS_new = output with the same size such as TS_old; if no video errors occur, then the values of TS_new and TS_old are equal
	video_errors = matrix with same size such as TS_old; optional output; it indicates with zero and ones at which time point a video error occurred

 
## References
Altmann, U. (2010). Interrater-Reliabilität= 1 in Videostudien? Automatisierte Erhebung von Nonverbalität in einem Experiment zur Kooperation von Schülern (Automated coding of nonverbal behavior in an experiment on the cooperation of students). Erziehungswissenschaftliche Forschung - nachhaltige Bildung. Beiträge zur 5. DGfE-Sektionstagung "Empirische Bildungsforschung"/AEPF-KBBB im Frühjahr 2009, 261-267. 

Altmann, U. (2011). Investigation of movement synchrony using windowed cross-lagged regression Analysis of Verbal and Nonverbal Communication and Enactment. The Processing Issues (pp. 335-345): Springer.

Altmann, U. (2013). Synchronisation nonverbalen Verhaltens [Synchronization of nonverbal behaviours]. Berlin: Springer.

Altmann, U., Thielemann, D., Dittmann, J., Knitter, L. A., Worrack, S., Deisenhofer, A.-K., . . . Strauss, B. (2018). Introduction, Practical Guide, and Validation Study for Measuring Body Movements Using Motion Energy Analysis. Manuscript in preparation. 

Bobick, A. F. (1997). Movement, activity and action: the role of knowledge in the perception of motion. Philosophical Transactions of the Royal Society of London B: Biological Sciences, 352(1358), 1257-1265. 

Boehme, H.-J., Braumann, U.-D., Brakensiek, A., Corradini, A., Krabbes, M., & Gross, H.-M. (1998). User localisation for visually-based human-machine-interaction. Paper presented at the Third IEEE International Conference on Automatic Face and Gesture Recognition.

Galbusera, L., Finn, M. T., & Fuchs, T. (2016). Interactional synchrony and negative symptoms: An outcome study of body-oriented psychotherapy for schizophrenia. Psychother Res, 1-13. doi: 10.1080/10503307.2016.1216624

Grammer, K., Honda, M., Juette, A., & Schmitt, A. (1999). Fuzziness of nonverbal courtship communication unblurred by motion energy detection. Journal of personality and social psychology, 77(3), 487. 

Katsumata, G., Ogawa, H., & Komori, M. (2009). Evaluation of students’ interests using analysis of speech-driven body movement entrainment. Technical Report of The Institute of Electronics, Information and Communication Engineers, 109(27), 107-112. 
Koppensteiner, M., & Grammer, K. (2010). Motion patterns in political speech and their influence on personality ratings. Journal of Research in Personality, 44(3), 374-379. doi: 10.1016/j.jrp.2010.04.002

Kupper, Z., Ramseyer, F., Hoffmann, H., Kalbermatten, S., & Tschacher, W. (2010). Video-based quantification of body movement during social interaction indicates the severity of negative symptoms in patients with schizophrenia. Schizophrenia Research, 121, 90-100. 

Kupper, Z., Ramseyer, F., Hoffmann, H., & Tschacher, W. (2015). Nonverbal synchrony in social interactions of patients with schizophrenia indicates socio-communicative deficits. PLoS ONE, 10(12), e0145882. 

Paxton, A., & Dale, R. (2012). Frame-differencing methods for measuring bodily synchrony in conversation. Behavior Research Methods, 45(2), 329-343. doi: 10.3758/s13428-012-0249-2

Ramseyer, F. (2011). Nonverbal synchrony in psychotherapy: embodiment at the level of the dyad. The Implications of Embodiment: Cognition and Communication, 193-207. 

Ramseyer, F., & Tschacher, W. (2011). Nonverbal synchrony in psychotherapy: coordinated body movement reflects relationship quality and outcome. Journal of consulting and clinical psychology, 79(3), 284-295. doi: 10.1037/a0023419

Ramseyer, F., & Tschacher, W. (2014). Nonverbal synchrony of head-and body-movement in psychotherapy: different signals have different associations with outcome. Frontiers in psychology, 5, 979. 

Tschacher, W., Rees, G. M., & Ramseyer, F. (2014). Nonverbal synchrony and affect in dyadic interactions. Frontiers in psychology, 5, 1323. 

Watanabe, T. (1983). A study of motion-voice synchronization. Bulletin of the Japanese Society of Mechanical Engineers, 26(222), 2244-2250. doi: 10.1299/jsme1958.26.2244


