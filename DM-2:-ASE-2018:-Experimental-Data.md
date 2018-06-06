This page contains the experimental data for DroidMate-2 (DM-2), including per app results, for the dataset evaluated for the ASE'18. For convenience you can use a precompiled [runnable jar](https://github.com/uds-se/droidmate/blob/release/jars/DM2-1.0-RC1.jar) to easily try it out. Note that the updated source code is in the DEV branch.

You can watch a demo video of DM-2, running on a modified OpenSTF device farm on Bart Runner [here](https://youtu.be/6SBRb0qWEIw).

Coverage per app (average of 10 runs):

|Tested App | DM-2 | DroidBot | Monkey|
|:-------|:----:|:--------:|:------:|
|a2dp.Vol |  47%  |  27%    |  18%  |
|com.android.keepass| 43% | 35% | 27% |
|com.crazyhitty.chdev.ks.munch| 51% | 37% | 11% |
|com.dougkeen.bart| 52% | 51% | 14% |
|com.haringeymobile.ukweather|49%|48%|21%|
|com.lubosmikusiak.articuli.derdiedas|49%|14% (crashed during each run)|63%|
|com.nloko.android.syncmypix|17%|17%|12%|
|com.teleca.jamendo|37%|38%|42%|
|com.wikihow.wikihowapp|56%|41%|29%|
|de.delusions.measure|51%|55%|36%|
|de.drhoffmannsoft.pizza|74%|72%|74%|
|de.homac.Mirrored| 68% | 53% | 29% |
|***OVERALL AVERAGE***|**49%**|**41%**|**28%**|

Table data (Excel):
* [Results](https://github.com/uds-se/droidmate/blob/release/doc/ASE-2018/summarized_results.xlsx)

Overall results for statement coverage over time (PDF):
* [Overall results](https://github.com/uds-se/droidmate/blob/release/doc/ASE-2018/overall.pdf)
