As described [here](https://github.com/ethz-asl/tmplanner/wiki/Code-Structure-and-Interface), `tmplanner_node` outputs visualization information on several topics. These can be visualized using the ROS package [rviz](http://wiki.ros.org/rviz). To start the visualizer, type:

``
rosrun rviz rviz
``

The `viz` folders in `tmplanner_discrete` and `tmplanner_continuous` provide example .viz rviz configurations for the two planners that can be loaded directly in the examples. To modify these for your application, simply change the topic names through the rviz GUI for the correct namespace. Additions to the output topics are welcome!

<p align="center"><img src="https://preview.ibb.co/cbZiDG/Screenshot_from_2017_11_02_14_32_15.png" width="400" /></p>