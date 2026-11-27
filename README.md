# studyTimeTracking
A simple study time tracking program working on Linux's terminal written by C++.
## Overview

This program is a simple tool for tracking study time, household chores, and other activities.
Let’s put an end to the nightmare of jotting down times on paper one day, switching to Excel the next, or even losing track of where you wrote things down.
In Version 1, as a prototype, we limited the functionality to simply recording data.

Starting with Version 2, I plan to add features such as tracking what percentage of your day is spent on a given activity. I also intend to include predictive features based on past records—for example, if you typically read for about 2 hours every day, but last week’s average was 3.5 hours and the week before that was 1 hour, the program could estimate that you’ll likely read for around 2 hours based on a simple calculation.


## System Requirements
Development Environment: Linux Mint 22.3 (as of September 22, 2026)
This application is designed to run on Linux only; at this stage, it does not support Windows, Mac OS, Android, or iOS.

## Usage

cd src/v.x.x

g++ main.cpp

./a.out

## Images

![studyTimeTracker](image/image.png)

## Features 
The design is memory-efficient: it avoids using simple `int` or `char` types and instead uses `std::int32_t` or `std::int16_t` for integer values.

## License 

license is "[LICENSE](LICENSE)"
