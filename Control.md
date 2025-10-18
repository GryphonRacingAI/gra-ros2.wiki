# Control

Take input from Path Planning Module and move the ADS_DV.

Last year's team did some research and decided to use MPPI and **MPC** controllers with MATLAB for the control module.

May need MATLAB pre-requisites.

## Papers to Read to learn more on MPPI
- [Path Planning and Control](https://static1.squarespace.com/static/5e2a78aea2dc434ac475b5a4/t/615ee7754fb3ae56ba011134/1731809144631/Adam+Slomoi+-+Path+Planning+and+Control+in+an+Autonomous+Formula+Student+Vehicle.pdf)
- [AMZ Driverless: The Full Autonomous Racing System](https://arxiv.org/pdf/1905.05150) Go through the section 5 (Control) of this paper.

- [EUFS MPPI](https://gitlab.com/eufs/mppi_sycl)

### Approach 1: MATLAB for Control wrapped with ROS2
- [Understanding Model Predictive Control in MATLAB](https://youtube.com/playlist?list=PLn8PRpmsu08ozoeoXgxPSBKLyd4YEHww8&si=5Ja-CnquXhLKxnDb)

## Approach 2: Implementing Control using [nav2](https://docs.nav2.org/configuration/packages/configuring-mppic.html) instead
- [QUTMS Driverless](https://github.com/QUT-Motorsport/QUTMS_Driverless) uses Nav2 libraries
