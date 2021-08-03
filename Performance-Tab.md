The Performance tab shows a flame graph of the creation time for your components. Look at longer and deeper portions of the graph for potential performance bottlenecks.

[[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_perf_flame.png|alt=octocat]]

## Record Performance Data
Use the Record [[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_icon_record.png|alt=octocat]], Clear [[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_icon_clear.png|alt=octocat]], and Show current collected [[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_icon_collected.png|alt=octocat]] buttons to gather performance data about specific user actions or collections of user actions.

1. To start gathering performance data, press [[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_icon_record.png|alt=octocat]].
2. Take one or more actions in the app.
3. To stop gathering performance data, press [[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_icon_record_stop.png|alt=octocat]].

The flame graph for your actions displays. To see the graph before you stop recording, press the [[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_icon_collected.png|alt=octocat]] button.

## See More Performance Details for a Component
Hover over a component in the flame graph to see more detailed information about that component in the bottom-left corner. The component complexity and timing information can help diagnose performance issues.



This measure... | Is the time it took to complete... |
--- | --- |
Self time |	The current function. It excludes the completion time for functions it invoked.
Aggregated self time |	All invocations of the function across the recorded timeline. It excludes the completion time for functions it invoked.
Total time| 	The current function and all functions that it invoked.
Aggregated total time | 	All invocations of the function across the recorded timeline, including completion time for functions it invoked.


[[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_perf_details.png|alt=octocat]]

## Narrow the Timeline
Drag the vertical handles on the timeline to select a time window to focus on. Zoom in on a smaller time window to inspect component creation time for potential performance hot spots.

[[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_perf_narrow_timeline.png|alt=octocat]]
