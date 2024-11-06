# Ресурсы

- [Книги по ROS](https://disk.yandex.ru/d/U3-3qKZDIn3_FA)
- [Как изучить ROS](https://www.youtube.com/watch?v=bH7hBKgb2Vg)
- [Туториал по созданию робота](http://gazebosim.org/tutorials/?tut=build_robot)
- [Отличная книга для начинающих](http://docs.voltbro.ru/starting-ros/)
- [О стеке навигации](https://habr.com/ru/post/479636/)
- [Гайд по Sensor Fusion](https://github.com/methylDragon/ros-sensor-fusion-tutorial)
- [Настройка TEB](https://mowito-navstack.readthedocs.io/en/latest/step_5c.html)
- Отличный ресурс для работы/изучения ROS
    - [https://www.theconstructsim.com/](https://www.theconstructsim.com/)
    - Карта знаний [https://www.theconstructsim.com/wp-content/uploads/2020/02/ROS-CLASSIC-MIND-MAP.pdf](https://www.theconstructsim.com/wp-content/uploads/2020/02/ROS-CLASSIC-MIND-MAP.pdf)
- [Статья с основными TF для робота](http://wiki.ros.org/hector_slam/Tutorials/SettingUpForYourRobot)
- [Пример репозитория JetsonCar](https://github.com/mindThomas/JetsonCar)
- [Если вдруг кто-то хотел поуправлять Спотом от Бостона =)](https://www.reddit.com/r/Python/comments/hhthui/spot_micro_pybullet_simulation_openai_gym_env/?utm_medium=android_app&utm_source=share)
- [Набор реализаций алгоритмов для робототехники](https://github.com/AtsushiSakai/PythonRobotics)
    - Голый Python, но можно обернуть в ROS
- [Канал с обучающими видео](https://www.youtube.com/c/TheConstruct)
    - У них еще свой сервис, в котором можно вести разработку онлайн
- [Еще канал с обучалками](https://www.youtube.com/c/VLSystems)
- [Профиль Хабра с полезными статьями - zoldaten](https://habr.com/ru/users/zoldaten/posts/)
- [Описание практики разбиения стека на пакеты](https://roboticsbackend.com/package-organization-for-a-ros-stack-best-practices/)
- [Arxiv гайд по настройке стека навигации](https://arxiv.org/pdf/1706.09068.pdf)
- [Курс по ТАУ](https://www.youtube.com/playlist?list=PLm79qWJUNuVy5MdPcPfIBEXMdSPrDBjQz)
- [Курс по робототехнике](https://www.reddit.com/r/computervision/comments/df8bkx/full_upenn_robotics_specialization_in_a_neat/)
- [Интересные лабораторные с задачками](https://vnav.mit.edu/)
- [Ресурс про координатные системы и операции над ним](http://motion.cs.illinois.edu/RoboticSystems/CoordinateTransformations.html)
- [Видео с описание принципа работы дифференциала в машинах](https://www.reddit.com/r/Damnthatsinteresting/comments/133b6n4/how_differential_gears_work_1937/?utm_name=androidcss)

# Симуляторы

- [Симулятор от LG](https://www.svlsimulator.com/)
    - [https://github.com/lgsvl/simulator](https://github.com/lgsvl/simulator)
- [https://github.com/carla-simulator/carla](https://github.com/carla-simulator/carla)

# Интеграция с другими инструментами

- Полезный плагины для VSCode:
    - [https://github.com/OTL/vscode-urdf](https://github.com/OTL/vscode-urdf)
    - [https://github.com/ms-iot/vscode-ros](https://github.com/ms-iot/vscode-ros)
- Связка ROS и Unreal [https://github.com/maucoen/UnrealNavigation](https://github.com/maucoen/UnrealNavigation)
- Связка ROS и Unity [https://github.com/Unity-Technologies/Unity-Robotics-Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub)

# Заметки

- [Данные из MIT в формате bag](https://projects.csail.mit.edu/stata/downloads.php)
- [https://github.com/ZJU-FAST-Lab/ego-planner](https://github.com/ZJU-FAST-Lab/ego-planner)
- Апдейт после `catkin_make` для `zsh`
    - `source devel/setup.zsh`
- Кинематика Аккермана
    - [Ackerman Steering](http://datagenetics.com/blog/december12016/index.html)
- [https://github.com/sprinkjm/catvehicle](https://github.com/sprinkjm/catvehicle)
- [**How to implement ros_control on a custom robot**](https://slaterobotics.medium.com/how-to-implement-ros-control-on-a-custom-robot-748b52751f2e)
- [https://github.com/generalized-intelligence/GAAS](https://github.com/generalized-intelligence/GAAS)
- TensorRT
    - [https://docs.nvidia.com/deeplearning/sdk/tensorrt-developer-guide/index.html#initialize_library](https://docs.nvidia.com/deeplearning/sdk/tensorrt-developer-guide/index.html#initialize_library)

# Проблемы

```C
import rosbag
  File "/opt/ros/melodic/lib/python2.7/dist-packages/rosbag/__init__.py", line 33, in <module>
    from .bag import Bag, Compression, ROSBagException, ROSBagFormatException, ROSBagUnindexedException
  File "/opt/ros/melodic/lib/python2.7/dist-packages/rosbag/bag.py", line 53, in <module>
    from Cryptodome.Cipher import AES
ModuleNotFoundError: No module named 'Cryptodome'
```

**Проблема**: запуск melodic и ниже под третьим питоном

Решение: запускайте под вторым =)

---