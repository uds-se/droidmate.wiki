# Output

DroidMate can be configured to output a variety of information. By default the following information can be generated:

| Output | Location |
---------|-----------
| Execution trace | `out/droidMate/model/<apk>/trace*.csv` |
| Logcat | `out/droidMate/logs` |
| Coverage over time (1)  | `out/droidMate/coverage/<apk>` |
| Model | `out/droidMate/model/<apk>` | 
| State graph | `out/droidMate/` |
| Crashlist | `out/droidMate/model/<apk>/crashlist.txt` | 
| Uniquely widgets observed and clicked | `out/droidMate/report/<apk>/views.txt` | 
| Activities seen (2) | `out/droidMate/report/<apk>/activitiesSeen.txt` | 
| APIs per action (2) | `out/droidMate/report/<apk>/apiActionTrace.txt` | 
| APIs per widget (2) | `out/droidMate/report/<apk>/widget_api_trace.txt` | 
| APIs observed over time (2) | `out/droidMate/report/<apk>/apiCount.pdf` | 

(1) Only available if the app is instrumented for coverage

(2) Only available if the app is instrumented for API monitoring