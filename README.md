# mirs_container

MIRS 260x 用の ROS 2 Docker 開発環境です。このREADMEでは、コンテナの操作とコンテナ内エイリアスだけを説明します。

RViz や rqt を使うネイティブLinux環境では、起動前にX11転送を許可します。
```bash
xhost +local:
```

## ワークスペースの対応

| サービス | ホストのワークスペース | コンテナ内の作業先 |
|---|---|---|
| `ros` / `ros-nvidia` | `ws_real` | `/home/developer/ws` |
| `ros-simulation` / `ros-simulation-nvidia` | `ws_sim` | `/home/developer/ws` |

両環境の`build/`・`install/`・`log/`・運用地図は別々です。
シミュレーションのノード・launch・設定は独立したソースです。
共有ロジックのヘッダ・Pythonモジュールと外部依存を読み取り専用で参照します。
実機のlaunch・設定ディレクトリや`install/`はsimコンテナにマウントしません。
simサービスは独立した定義で、特権・実機デバイス・ホストDBus・
ホストネットワーク/IPC/PIDを使用しません。
ROS操作は`docker compose exec ros-simulation bash`で行ってください。
Foxgloveは`127.0.0.1:8766`をコンテナの8766番へ公開します。
Compose設定は`ws_real/container`で管理し、第三のワークスペースは使用しません。

ディレクトリ移動前から動いているコンテナは終了し、必要なサービスを
`docker compose up -d --force-recreate <サービス名>`で作り直してください。
ビルド成果物は各ワークスペースで再生成してください。

## 起動

通常の`ros`サービスは物理デバイス用のROS Domain ID `90`、
シミュレーション用の`ros-simulation`サービスは`91`を使います。
コンテナ内の全端末がサービスごとのIDを継承します。

```bash
# MIRSディレクトリからJazzyの設定へ移動
cd ws_real/container/jazzy
# イメージのビルド
docker compose build
# 実機用（Domain ID 90）
docker compose up -d ros
# コンテナの中に入る
docker compose exec ros bash
# ソース内の package.xml にある依存を rosdep でインストール
cd /home/developer/ws
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro jazzy -r -y
```

## NVIDIA GPUを使う起動

ホストのNVIDIAドライバと、Docker向けに設定済みのNVIDIA Container Toolkitが必要です。
設定方法は[NVIDIAのインストール手順](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)を参照してください。
GPUの割り当てには[ComposeのGPU予約](https://docs.docker.com/compose/how-tos/gpu-support/)を使います。
Gazebo・RVizの描画用にgraphics・display、GPU確認用にutilityのドライバ機能も有効にします。

`ws_real/container/jazzy`または`ws_real/container/humble`で、サービス名を指定して起動します。
`ros-nvidia`は`extends`で`ros`の開発環境を継承し、GPU設定を追加した実機用サービスです。
`nvidia`プロファイルに属するため、通常の`docker compose up -d`では起動しません。
サービス名を明示するとプロファイルの指定なしで起動できます。

```bash
# 通常起動
docker compose up -d ros
# 切り替え前に開発コンテナを終了、削除
docker compose --profile nvidia down
# NVIDIA GPUを使って起動
docker compose up -d ros-nvidia
# GPUがコンテナから見えることを確認
docker compose exec ros-nvidia nvidia-smi
# コンテナに入る
docker compose exec ros-nvidia bash
# 終了
docker compose --profile nvidia down
# GPU割り当てを外して起動する場合
docker compose up -d ros
# NVIDIA GPUを使うシミュレーション（Domain ID 91）
docker compose up -d ros-simulation-nvidia
```

シミュレーションのDomain IDはGPUの有無にかかわらず91です。
GPU用サービスも`ros`または`ros-simulation`を継承します。
シミュレーション用（Domain ID 91）は次のとおり起動します。

```bash
docker compose up -d ros-simulation
docker compose exec ros-simulation bash
```

GPU用コンテナ名には`-nvidia`が付きます。実機・simそれぞれでCPU版とGPU版の
同時起動を避け、どちらか一方を使います。
切り替え時は上記の`down`で起動中のコンテナを削除してください。
`docker compose --profile nvidia up -d`は両方を起動対象にするため使用せず、
サービス名を指定してGPU構成を選びます。既存コンテナ内だけに保存したデータは
削除されるため、成果物はバインドマウントされたワークスペースに保存してください。
描画用のX11接続には、通常起動と同じDISPLAY設定とX11へのアクセス許可が必要です。
`nvidia-smi`はGPUへのアクセス確認であり、Gazeboの描画にGPUが使われた証明にはなりません。
RTAB-MapのICP処理が自動的にGPU化される設定でもありません。

## コンテナ内エイリアス

`mirs`・`slam`・`nav`・`savemap`は実機用です。simではsimulationのlaunchを明示してください。

| エイリアス | 実体 |
|---|---|
| `ru` | `rosdep update` |
| `ri` | `rosdep install --from-paths src --ignore-src --rosdistro jazzy -r -y` |
| `cb` | `colcon build --symlink-install` |
| `cbs` | `colcon build --symlink-install --packages-select` |
| `cbt` | `colcon build --symlink-install --packages-up-to` |
| `si` | `source install/setup.bash` |
| `mirs` | `ros2 launch mirs mirs.launch.py` |
| `slam` | `ros2 launch mirs slam.launch.py` |
| `nav` | `ros2 launch mirs nav.launch.py` |


ROS 2パッケージの使い方は [mirs](https://github.com/mirs260x/mirs) を参照してください。

## 終了

```bash
# コンテナから出る
exit
# コンテナを終了、削除
docker compose down
xhost -local:
```

## apt・rosdepによる依存管理

配布済みパッケージは`package.xml`へ依存を記載し、次のコマンドで探索して導入します。

```bash
cd /home/developer/ws
rosdep update --rosdistro jazzy
rosdep install --from-paths src --ignore-src --rosdistro jazzy -r -y
```

GLIMは公式PPAのCPU版を使います。Jazzy・HumbleのDockerfileに配布元とローカルrosdep定義を
登録しています。設定追加前に作成したイメージは再ビルドが必要です。
Linefitはこの環境用のapt配布を確認できていないため、`ws_sim/linefit.repos`で固定したソース取得を使います。
第三者ソースやインストール済み依存の直接編集は行いません。

## 運用地図の保存先

`savemap <名前>`は`/home/developer/ws/maps/real/<名前>.yaml`と画像へ保存します。
`savemap`関数はDockerイメージ作成時に設定するため、既存コンテナではイメージ再ビルド後に反映されます。
再ビルド前はmirsのREADMEにある`map_saver_cli`コマンドで同じ保存先を指定してください。
実機サービスではホストの`ws_real/maps/real/`に保存されます。
シミュレーションサービスの地図は`/home/developer/ws/maps/simulation/`
（ホストの`ws_sim/maps/simulation/`）、
配布サンプルはmirsパッケージ内の`maps/es.yaml`です。
