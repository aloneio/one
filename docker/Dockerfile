# Project-wide development image for the one_ws workspace.
# ROS 2 Jazzy uses Gazebo Harmonic through its binary packages.
FROM ros:jazzy-ros-base-noble

RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        build-essential \
        can-utils \
        cmake \
        gdb \
        git \
        iproute2 \
        libeigen3-dev \
        libgl1-mesa-dri \
        liburdfdom-tools \
        python3-colcon-common-extensions \
        python3-pytest \
        python3-rosdep \
        python3-venv \
        ros-jazzy-gz-ros2-control \
        ros-jazzy-joint-state-publisher-gui \
        ros-jazzy-moveit \
        ros-jazzy-robot-state-publisher \
        ros-jazzy-ros-gz \
        ros-jazzy-ros2-control \
        ros-jazzy-ros2-controllers \
        ros-jazzy-rosbag2 \
        ros-jazzy-rosbag2-storage-mcap \
        ros-jazzy-rqt-graph \
        ros-jazzy-rqt-plot \
        ros-jazzy-rviz2 \
        ros-jazzy-tf2-tools \
        ros-jazzy-xacro \
        tmux \
        xauth \
        xvfb \
    && rm -rf /var/lib/apt/lists/*

# Reuse the base image's Ubuntu account and match the host UID/GID when needed.
ARG DEV_UID=1000
ARG DEV_GID=1000
RUN group="$(getent group "$DEV_GID" | cut -d: -f1)" \
    && if [ -z "$group" ]; then groupadd --gid "$DEV_GID" developer && group=developer; fi \
    && usermod --uid "$DEV_UID" --gid "$group" --login developer --home /home/developer --move-home ubuntu \
    && install -d -o developer -g "$group" /one_ws

ENV HOME=/home/developer
USER developer
WORKDIR /one_ws

# The base image entrypoint sources the ROS 2 environment.
CMD ["bash"]
