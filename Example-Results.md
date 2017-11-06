# Experimental Results

This page provides an example application of our framework in a real platform experiments for monitoring a continuous variable (`tmplanner_continuous`). In our field experiment set-up, we used the DJI Matrice 100 quadrotor UAV equipped with the Intel RealSense ZR300 depth camera for taking measurements. For further details about the platform and low-level software architecture, please refer to the publication below, and visit our [DJI SDK repository](https://github.com/ethz-asl/dji_onboard_sdk_ros).

I. Sa, M. Kamel, R. Khanna, M. Popovic, J. Nieto and R. Siegwart, **"Dynamic System Identification, and Control for a cost effective open-source VTOL MAV"**, 2017. ([PDF](https://arxiv.org/abs/1701.08623))

```bibtex
@inproceedings{sa2017fsr,
          author={Sa, Inkyu and Kamel, Mina and Khanna, Raghav and Popović, Marija and Nieto, Juan and Siegwart, Roland},
          title="{Dynamic System Identification, and Control for a cost effective open-source VTOL MAV}",
          booktitle={Field and Service Robotics},
          year={2017},
          address={Zurich},
          month={September}
}
```

<p align="center"><img src="https://s21.postimg.org/j0yoo6v07/m_crop.png" width="800" /></p>

***

#### `tmplanner_continuous`

Our framework was used to gather visual information about a farmland area with patchy distributions of vegetation. We chose to map hue channel from the images recorded by the on-board camera, as we found it to be the most distinguishable feature. The video below shows the planning procedure in action.

<p align="center"><a href="https://www.youtube.com/watch?v=ikztdvncez4
" target="_blank"><img src="https://preview.ibb.co/iJq0Cb/vlcsnap_2017_11_03_12h24m40s554.png" 
alt="Demonstration video" width="600" border="10"/></a></p>

The figures below show the evolution of the area map over time as measurements are collected.

<p align="center"><img src="https://preview.ibb.co/jyL8Xb/Screenshot_from_2017_09_25_00_28_56.png" width="500" /><img src="https://image.ibb.co/mSz7Qw/Screenshot_from_2017_09_25_00_36_13.png" width="90" /></p>

Finally, the plot below shows how the uncertainty of the map (measured by the trace of the covariance matrix) reduces during the mission.

<p align="center"><img src="https://preview.ibb.co/b94fdG/Screenshot_from_2017_11_03_12_46_52.png" width="400" /></p>

These visualizations were produced using the logging tools available in the repository, described [here](https://github.com/ethz-asl/tmplanner/wiki/Logging).


***

# Simulation Results

For MATLAB-based simulation evaluations and results using our frameworks, please refer to our publications:


* For our discrete variable planner:

Marija Popović, Gregory Hitz, Juan Nieto, Inkyu Sa, Roland Siegwart, and Enric Galceran “**Online Informative Path Planning for Active Classification Using UAVs**”. In *IEEE Int. Conf. on Robotics and Automation* (ICRA), Singapore, May 2017.

```
@inproceedings{popovic2017icra,
  author={Popović, Marija and Hitz, Gregory and Nieto, Juan and Sa, Inkyu and Siegwart, Roland and Galceran, Enric},
  booktitle={Robotics and Autmation (ICRA), 2017 IEEE International Conference on},
  title={Online Informative Path Planning for Active Classification Using UAVs},
  year={2017},
  address={Singapore},
  month={May}
}
```

* For our continuous variable planner:

Marija Popović, Teresa Vidal-Calleja, Gregory Hitz, Inkyu Sa, Roland Siegwart, and Juan Nieto “**Multiresolution Mapping and Informative Path Planning for UAV-based Terrain Monitoring**”. In *IEEE/RSJ Int. Conf. on Intelligent Robots and Systems* (IROS), Vancouver, September 2017.
```
@inproceedings{popovic2017iros,
  author={Popović, Marija and Vidal-Calleja, Teresa and Hitz, Gregory and Sa, Inkyu and Siegwart, Roland and Nieto, Juan},
  booktitle={Intelligent Robots and Systems (IROS), 2017 IEEE International Conference on},
  title={Multiresolution Mapping and Informative Path Planning for UAV-based Terrain Monitoring},
  year={2017},
  address={Vancouver},
  month={September}
}

```

### Highlight: Evaluation Against Coverage Planning

To evaluate our algorithms, we conducted a comparison against traditional fixed-altitude "lawnmower" coverage planning. The images below shows a screenshot of a MATLAB-based simulation for an active weed classification (discrete variable monitoring) task in precision agriculture. The pyramid in the figures shows the camera footprint, and the weed occupancy map at a particular instant during the mission is rendered. The plot depicts the variations in map entropy (uncertainty) over time. For this task, the results show that our approach produces a map with 45% lower entropy of the coverage path in the same amount of time. 

Similar evaluation results were obtained applying our strategy in a simulation for green biomass level mapping (continuous variable monitoring).

<p align="center"><img src="https://preview.ibb.co/cpXxsb/Screenshot_from_2017_11_03_12_57_45.png" width="500" /></p>