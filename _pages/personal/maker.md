---
title: "Maker Portfolio Documentation"
description: "Source code and documentation for my Maker Portfolio."
permalink: /maker/
author_profile: false

sitemap: false
robots: noindex, follow

project_schema: true
project_type: SoftwareSourceCode

feature_row_projects:
  - image_path: /assets/images/first/9128-2025-cycle.gif
    title: "FRC REEFSCAPE: 2025 Season"
    excerpt: 'Within our [robot codebase](https://github.com/itkan-robotics/RobotCode2025Public), I programmed multiple iterations of our [auto-alignment algorithm](https://github.com/itkan-robotics/RobotCode2025Public/blob/main/src/main/java/frc/robot/commands/SmartAlignProfiledPID.java), as well as our [operator selection system](https://github.com/itkan-robotics/RobotCode2025Public/blob/main/src/main/java/frc/robot/util/AutoScoreSelection.java) and its visualization, which allowed the operator to select a scoring location in advance and verify their selection before executing the alignment.'
    url: "/robotics/reefscape/"
    btn_label: "Read More"
    btn_class: "btn--inverse"

  - image_path: /assets/images/first/itkan-frc-9128-cycle-4-3-crop.gif
    title: "FRC REBUILT: 2026 Season"
    excerpt: 'Within our [robot codebase](https://github.com/itkan-robotics/RobotCode2026Public), I implemented [vision-based pose estimation](https://github.com/itkan-robotics/RobotCode2026Public/blob/5c293730eef574d6605cb5d8ca5c2e8553fb609a/src/main/java/frc/robot/subsystems/vision/Vision.java#L51-L130) using the AdvantageKit templates to more accurately track the position of our robot. I used this improved localization to develop an [autonomous alignment algorithm](https://github.com/itkan-robotics/RobotCode2026Public/blob/5c293730eef574d6605cb5d8ca5c2e8553fb609a/src/main/java/frc/robot/commands/AutoAlignToHubDuringAuto.java) and [distance-based shooting](https://github.com/itkan-robotics/RobotCode2026Public/blob/5c293730eef574d6605cb5d8ca5c2e8553fb609a/src/main/java/frc/robot/commands/DistanceBasedShotCommand.java) for both autonomous and teleoperated operation.'
    url: "/robotics/reefscape/"
    btn_label: "Read More"
    btn_class: "btn--inverse"

  - image_path: /assets/images/first/33791-cycle.gif
    title: "FTC DECODE: 2025-2026 Season"
    excerpt: 'Within our [robot codebase](https://github.com/wolverine-robotics/ftc33791-2526-basebot), I applied my experience from FRC 2025 to [calculate the distance between our robot and an AprilTag](https://github.com/wolverine-robotics/ftc33791-2526-basebot/blob/e25ec4ae69427ecfce07c8c975f6a9a4d54286b9/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/Teleop_Basebotv2.java#L460-L469), which I then used to [determine shooter velocity using an interpolated lookup table](https://github.com/wolverine-robotics/ftc33791-2526-basebot/blob/e25ec4ae69427ecfce07c8c975f6a9a4d54286b9/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/Teleop_Basebotv2.java#L479-L523). I also developed the foundations for our [solo and partner autonomous routines](https://github.com/wolverine-robotics/ftc33791-2526-basebot/tree/master/TeamCode/src/main/java/org/firstinspires/ftc/teamcode/pedroPathing) using PedroPathing.'
    url: "/robotics/decode/"
    btn_label: "Read More"
    btn_class: "btn--inverse"

  - image_path: /assets/images/personal/mantik/pid-sim.gif
    title: "Mantik: A FIRST Robotics-Centric Java Programming Curriculum"
    excerpt: 'Within [Mantik](https://mantik.netlify.app), I developed the [FTC](https://mantik.netlify.app/ftc) and [FRC](https://mantik.netlify.app/frc/) curricula and manually reviewed each lesson for accuracy. I also created a [PID simulator](https://mantik.netlify.app/pid-simulation/) based on the WPILib mechanism simulation tools and a [resources tab](https://mantik.netlify.app/resources/) consolidating useful materials from Chief Delphi and other online sources. Check out the [GitHub repository here](https://github.com/itkan-robotics/mantik/)!'
    url: "/robotics/decode/"
    btn_label: "Read More"
    btn_class: "btn--inverse"

  - image_path: /assets/images/personal/oralvision/team-pic.png
    title: "OralVision: Federated Machine Learning Intraoral Screening System"
    excerpt: 'For [OralVision](https://oral-vision.github.io), I primarily worked on the [system architecture](https://oral-vision.github.io/pages/technical.html#:~:text=System%20Architecture) and on modeling, constructing, and testing the [imaging device](https://github.com/oral-vision/imaging-device) responsible for capturing images and sending them to the inference system. I went through multiple design iterations to refine the device and am currently developing a [custom PCB](https://github.com/oral-vision/imaging-device-kicad/) to enable a more compact design.'
    url: "/robotics/decode/"
    btn_label: "Read More"
    btn_class: "btn--inverse"

  - image_path: /assets/images/rise/multigoalsar1.jpg
    title: "BU RISE: Benchmarking RL Algorithms with Search and Rescue Tasks"
    excerpt: 'I [modified SpecRLBench](https://github.com/akhaled247/RISE-2026), a specification-guided reinforcement learning benchmark, to include six search-and-rescue tasks and two customizable tasks across two tiers: [single-goal SAR tasks](https://github.com/akhaled247/SpecRLBench/tree/10b77429a5db954bb94b0158f4cd53cb0a2913da/specbench/envs/zones/safety-gymnasium/safety_gymnasium/tasks/safe_multi_agent/tasks/single_goal_sar), where agents needed to find either entrapped or surface casualties, and [multi-goal SAR tasks](https://github.com/akhaled247/SpecRLBench/tree/10b77429a5db954bb94b0158f4cd53cb0a2913da/specbench/envs/zones/safety-gymnasium/safety_gymnasium/tasks/safe_multi_agent/tasks/multi_goal_sar), where agents needed to rescue entrapped and surface casualties in that order. I then evaluated PPO and Lagrangian-PPO (based on the [SafePO implementation](https://github.com/akhaled247/Safe-Policy-Optimization/)) and [GenZ-LTL](https://github.com/akhaled247/GenZ-LTL/) on these tasks.'
    url: "/robotics/decode/"
    btn_label: "Read More"
    btn_class: "btn--inverse"
---

Below is a gallery of my Maker Portfolio projects, with links to their GitHub repositories, specific contributions I made to each codebase, and more detailed write-ups about my work. Because many of these projects were collaborative, I have linked directly to the sections of code I worked on to distinguish my contributions from those of my teammates. Working demonstrations are available in the [Read More](#🦫){: .btn .btn--inverse} sections, with the relevant footage also included in my submitted Maker Portfolio video. I hope you enjoy exploring my projects, and thank you for stopping by!

You can also find my GitHub profile [here](https://github.com/akhaled247).

{% include feature_row_filtered id="feature_row_projects"%}