FROM osrf/ros:jazzy-desktop-full
SHELL ["/bin/bash", "-c"]
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y \
    build-essential \
    cmake \
    git \
    python3-rosdep \
    sudo \
    vim \
    usbutils \
    python3-dbus-fast \
    xterm

RUN if [ ! -f /etc/ros/rosdep/sources.list.d/20-default.list ]; then rosdep init; fi

# GLIMの公式バイナリ配布元。依存本体はpackage.xmlをrosdepで探索して導入する。
RUN apt-get update && apt-get install -y curl gnupg ca-certificates && \
    curl -fsSL https://koide3.github.io/ppa/ubuntu2404/KEY.gpg -o /tmp/koide3-key.gpg && \
    gpg --dearmor --yes -o /usr/share/keyrings/koide3-ppa.gpg /tmp/koide3-key.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/koide3-ppa.gpg] https://koide3.github.io/ppa/ubuntu2404 ./" > /etc/apt/sources.list.d/koide3-ppa.list && \
    apt-get update
COPY rosdep-mirs.yaml /etc/ros/rosdep/mirs.yaml
RUN echo "yaml file:///etc/ros/rosdep/mirs.yaml" > /etc/ros/rosdep/sources.list.d/10-mirs.list

ARG UID=1000
ARG GID=1000
ARG USERNAME=developer
ARG ROS_DOMAIN_ID=90

# ubuntu 24.04からはデフォルトでubuntuユーザーがuid1000で存在するため一度消す
RUN deluser ubuntu && \
		groupadd -g ${GID} ${USERNAME} && \
    useradd -m -u ${UID} -g ${GID} -s /bin/bash ${USERNAME} && \
    usermod -aG dialout ${USERNAME} && \
		echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/${USERNAME} && \
		chmod 0440 /etc/sudoers.d/${USERNAME}

USER ${USERNAME}
WORKDIR /home/${USERNAME}/ws

RUN echo "source /opt/ros/jazzy/setup.bash" >> /home/${USERNAME}/.bashrc && \
	 	echo "[ -f install/setup.bash ] && source install/setup.bash" >> /home/${USERNAME}/.bashrc && \
    echo 'export PS1="\[\e[32m\]\u@mirs-sim\[\e[m\]:\[\e[34m\]\w\[\e[m\]\\$ "' >> /home/${USERNAME}/.bashrc && \
		echo "export RCUTILS_COLORIZED_OUTPUT=1" >> /home/${USERNAME}/.bashrc && \
    echo "alias cb='colcon build --symlink-install'" >> /home/${USERNAME}/.bashrc && \
    echo "alias cbs='colcon build --symlink-install --packages-select'" >> /home/${USERNAME}/.bashrc && \
    echo "alias cbt='colcon build --symlink-install --packages-up-to'" >> /home/${USERNAME}/.bashrc && \
    echo "alias ru='rosdep update'" >> /home/${USERNAME}/.bashrc && \
    echo "alias ri='rosdep install --from-paths src --ignore-src --rosdistro jazzy -r -y'" >> /home/${USERNAME}/.bashrc && \
    echo "alias si='source install/setup.bash'" >> /home/${USERNAME}/.bashrc && \
    echo "alias mirs='ros2 launch mirs mirs_launch.py'" >> /home/${USERNAME}/.bashrc && \
    echo "alias slam='ros2 launch mirs slam_launch.py'" >> /home/${USERNAME}/.bashrc && \
    echo "alias nav='ros2 launch mirs nav_launch.py'" >> /home/${USERNAME}/.bashrc && \
    echo "alias bagrec='ros2 bag record /imu/data_raw /imu/mag /scan /odom /tf /tf_static /cmd_vel -o field_\$(date +%F_%H%M)'" >> /home/${USERNAME}/.bashrc && \
    echo "savemap() { mkdir -p \"/home/${USERNAME}/ws/maps/real\" && ros2 run nav2_map_server map_saver_cli -f \"/home/${USERNAME}/ws/maps/real/\$1\" --ros-args -p map_subscribe_transient_local:=true -p save_map_timeout:=10.0; }" >> /home/${USERNAME}/.bashrc

CMD ["bash"]
