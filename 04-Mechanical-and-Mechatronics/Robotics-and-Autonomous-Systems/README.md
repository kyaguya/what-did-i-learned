# Robotics & Autonomous Systems

Robotics adalah bidang lintas disiplin yang menggabungkan matematika, mekanika, elektronika, embedded software, sensing, control, dan computer science. Robot bukan hanya mekanisme yang bergerak; ia adalah sistem yang mengindra, memperkirakan keadaan, mengambil keputusan terbatas, dan bertindak di lingkungan.

## Peta kompetensi
1. **Mathematics:** vectors, matrices, trigonometry, calculus, linear algebra.
2. **Mechanics:** coordinate frames, rigid-body motion, statics, dynamics.
3. **Electronics:** motors, drivers, sensors, encoders, power, signal conditioning.
4. **Programming:** Python, C++, Linux, data structures.
5. **Kinematics & Dynamics:** forward/inverse kinematics, robot dynamics.
6. **Control:** feedback, PID, stability, trajectory tracking.
7. **Perception:** camera, computer vision, localization, sensor fusion.
8. **Robot software:** ROS 2, nodes, topics, services, actions, launch, ros2_control.
9. **Planning:** path planning, navigation, manipulation, collision checking.
10. **Integration:** simulation, hardware-in-the-loop, testing, documentation.

## YouTube dan kuliah
| Sumber | Fokus | Urutan penggunaan |
|---|---|---|
| [Articulated Robotics](https://www.youtube.com/@ArticulatedRobotics) | ROS 2, robot software, sensors, simulation | Pengantar ROS 2 dan praktik |
| [Stanford CS223A — Introduction to Robotics](https://www.youtube.com/results?search_query=Stanford+CS223A+Introduction+to+Robotics) | Kinematics, dynamics, control | Setelah matematika dan mekanika dasar |
| [Modern Robotics — Northwestern University](https://modernrobotics.northwestern.edu/) | Robot kinematics, dynamics, planning, video supplements | Teori terstruktur |
| [QUT Robot Academy](https://robotacademy.net.au/) | Robot arms, kinematics, manipulators | Video pendek per konsep |
| [Get Into Robotics — YouTube & playlists](https://www.resourcesforrobotics.com/) | Kurasi channel, playlist, courses, simulators, projects | Menemukan sumber lanjutan |

## Dokumentasi dan simulasi
- [ROS 2 Documentation and Tutorials](https://docs.ros.org/en/rolling/Tutorials.html) — dokumentasi resmi; pilih distro yang masih didukung dan cocok dengan OS.
- [Gazebo](https://gazebosim.org/) — simulasi robot dan lingkungan.
- [Webots](https://cyberbotics.com/) — simulator robot open-source.
- [MuJoCo](https://mujoco.org/) — physics engine untuk simulasi dinamika dan kontrol.
- [MoveIt 2](https://moveit.picknik.ai/) — motion planning/manipulation untuk robot arms.
- [Nav2](https://docs.nav2.org/) — navigation stack untuk robot bergerak.
- [PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) — contoh algoritma robotika yang dapat dipelajari.

## Jalur praktik tanpa membeli robot
1. Pelajari koordinat, vektor, dan transformasi dengan gambar.
2. Simulasikan differential-drive robot atau manipulator.
3. Buat model sensor sederhana dan noise pada data.
4. Jalankan tutorial ROS 2 di lingkungan Linux yang terisolasi.
5. Dokumentasikan node graph, input/output, asumsi, dan hasil uji.

## Mini-project
- **Beginner:** simulasi differential-drive robot yang mengikuti lintasan.
- **Intermediate:** robot simulasi dengan sensor jarak dan obstacle avoidance.
- **Advanced:** manipulator sederhana dengan inverse kinematics dan trajectory control.

## Batas keselamatan
Mulai dengan simulasi atau robot kecil berdaya rendah. Jangan menguji robot bergerak di ruang publik tanpa pengamanan, emergency stop, pembatas area, dan pengawasan. Hindari aplikasi senjata atau targeting; fokus pada pendidikan, otomasi sipil, aksesibilitas, inspeksi aman, dan ketahanan infrastruktur.
