<!--lint ignore-->
# Awesome HPC（日本語） [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

[English README](README.md)

エンジニアと管理者のための、ハイパフォーマンスコンピューティング（HPC）のツールとリソース集です。バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

ハイパフォーマンスコンピューティング（HPC）とは、一般的なデスクトップ PC やワークステーションをはるかに上回る性能が得られるように計算資源を束ね、科学・工学・ビジネスの大規模な問題を解くための取り組みを広く指します。

> [dstdev/awesome-hpc](https://github.com/dstdev/awesome-hpc) ![](https://shvyac.github.io/b/dstdev/awesome-hpc.svg) からフォークし、2026 年 10 月に更新しました。移転・改名・アーカイブされたプロジェクトを反映し、新しいスケジューラ、ワークフローエンジン、性能可搬性レイヤー、ストレージを追加しています。

## 目次
<details>
  <summary><b>（クリックで展開）</b></summary>

- [プロビジョニング](#プロビジョニング)
- [ワークロードマネージャ](#ワークロードマネージャ)
- [パイプライン](#パイプライン)
- [アプリケーション管理](#アプリケーション管理)
- [コンパイラ](#コンパイラ)
- [MPI](#mpi)
- [並列計算](#並列計算)
- [ベンチマーク](#ベンチマーク)
- [その他](#その他)
- [性能解析・デバッグ](#性能解析デバッグ)
- [並列シェル](#並列シェル)
- [コンテナ](#コンテナ)
- [環境管理](#環境管理)
- [可視化](#可視化)
- [並列ファイルシステム](#並列ファイルシステム)
- [プログラミング言語](#プログラミング言語)
- [監視](#監視)
- [学術誌](#学術誌)
- [ポッドキャスト](#ポッドキャスト)
- [ブログ・ニュース](#ブログニュース)
- [カンファレンス](#カンファレンス)
- [Web サイト](#web-サイト)
- [ユーザーグループ](#ユーザーグループ)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

</details>

## プロビジョニング
- [Grendel](https://grendel.readthedocs.io/) ![](https://shvyac.github.io/b/ubccr/grendel.svg) - HPC Linux クラスタ向けのベアメタル・プロビジョニングシステム（[ソースコード](https://github.com/ubccr/grendel)） `GPL-3`。
- [xCAT](https://xcat.org/) ![](https://shvyac.github.io/b/xcat2/xcat-core.svg) - あらゆる規模のクラスタの展開・管理ツールキット。2023 年に発表された開発終了は撤回され、xCAT Consortium のもとで開発が続いている（[ソースコード](https://github.com/xcat2/xcat-core)） `EPL-1.0`。
- [Confluent](https://xcat2.github.io/confluent-docs/) ![](https://shvyac.github.io/b/xcat2/confluent.svg) - スケールアウト型サーバー構成の初期構築・展開・運用ツール。xCAT プロジェクトが長期的な後継として推奨（[ソースコード](https://github.com/xcat2/confluent)） `Apache-2.0`。
- [Warewulf](https://warewulf.org/) ![](https://shvyac.github.io/b/warewulf/warewulf.svg) - ベアメタル／仮想マシンからなる大規模クラスタ向けの、ステートレス・ディスクレスなコンテナ OS プロビジョニングシステム（[ソースコード](https://github.com/warewulf/warewulf)） `BSD-3`。
- [OpenCHAMI](https://openchami.org/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/OpenCHAMI/release.svg) - HPC クラスタのプロビジョニング・管理のためのクラウドネイティブなマイクロサービス群（LANL 主導、HPSF プロジェクト）（[ソースコード](https://github.com/OpenCHAMI/release)） `MIT`。
- [OpenHPC](https://openhpc.community/) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/openhpc/ohpc.svg) - Linux Foundation プロジェクト。コミュニティが構築した HPC ソフトウェアスタックとインストールレシピを提供。v4.2（2026年11月）ではプロビジョナ（Warewulf・OpenCHAMI・xCAT）、リソースマネージャ、モジュールシステムを選択可能（[ソースコード](https://github.com/openhpc/ohpc)） `Apache-2.0`。
- [Rocks](http://www.rocksclusters.org/) - Linux クラスタ構築用の Linux ディストリビューション。現在は開発停止（最終リリースは 2017 年の 7.0） `other`。
- [Cobbler](https://cobbler.github.io/) ![](https://shvyac.github.io/b/cobbler/cobbler.svg) - ネットワークインストール環境をすばやく構築できる Linux インストールサーバー（[ソースコード](https://github.com/cobbler/cobbler)） `GPL-2.0`。
- [Base Command Manager](https://docs.nvidia.com/base-command-manager/index.html) - NVIDIA Base Command Manager（旧 Bright Cluster Manager）。異種混在クラスタを迅速に構築・管理できる `Proprietary`。
- [Scyld](https://www.penguinsolutions.com/computing/products/software/scyld-clusterware/) - 1990 年代に NASA で生まれた Beowulf クラスタの流れをくむ Scyld ClusterWare `Proprietary`。
- [BlueBanquise](https://bluebanquise.com) ![](https://shvyac.github.io/b/bluebanquise/bluebanquise.svg) - Python と Ansible で構築されたオープンソースのクラスタ展開・管理スタック（[ソースコード](https://github.com/bluebanquise/bluebanquise)） `MIT`。

## ワークロードマネージャ
- [Slurm](https://slurm.schedmd.com/documentation.html) ![](https://shvyac.github.io/b/SchedMD/slurm.svg) - 無料・オープンソースで高いスケーラビリティを持つワークロードマネージャ／ジョブスケジューラ。開発元 SchedMD は 2025 年 12 月に NVIDIA が買収。最新リリース系列は 26.05（[ソースコード](https://github.com/SchedMD/slurm)） `GPL-2.0`。
- [OpenPBS](https://www.openpbs.org/) ![](https://shvyac.github.io/b/openpbs/openpbs.svg) - HPC 環境のジョブスケジューリングとワークロード管理を最適化するソフトウェア（[ソースコード](https://github.com/openpbs/openpbs)） `AGPL-3.0`。
- [Flux](https://flux-framework.org/) ![](https://shvyac.github.io/b/flux-framework/flux-core.svg) - LLNL が開発する次世代の階層型リソースマネージャ／スケジューラ。単体でも他のスケジューラの中に入れ子でも使える（[ソースコード](https://github.com/flux-framework/flux-core)） `LGPL-3.0`。
- [HTCondor](https://htcondor.org/) ![](https://shvyac.github.io/b/htcondor/htcondor.svg) - 大量の独立ジョブを扱うハイスループット・コンピューティング向けワークロードマネージャ（[ソースコード](https://github.com/htcondor/htcondor)） `Apache-2.0`。
- [LSF](https://www.ibm.com/products/hpc-workload-management) - IBM のジョブスケジューラ／ワークロード管理ソフトウェア `Proprietary`。
- [Grid Engine](https://www.siemens.com/en-us/products/hpcworks/grid-engine/) - HPCWorks Grid Engine（旧 Univa／Altair Grid Engine）。Altair の買収により現在は Siemens の製品 `Proprietary`。
- [Moab](https://adaptivecomputing.com/moab-hpc-suite/) - ワークロード管理・ジョブスケジューラ `other`。
- [Torque](https://github.com/adaptivecomputing/torque) ![](https://shvyac.github.io/b/adaptivecomputing/torque.svg) - Adaptive Computing のワークロード管理・ジョブスケジューラ `other`。
- [Volcano](https://volcano.sh/) ![](https://shvyac.github.io/b/volcano-sh/volcano.svg) - AI／ML、ビッグデータ、HPC 向けの Kubernetes 上のバッチシステム（CNCF プロジェクト）（[ソースコード](https://github.com/volcano-sh/volcano)） `Apache-2.0`。
- [Kueue](https://kueue.sigs.k8s.io/) ![](https://shvyac.github.io/b/kubernetes-sigs/kueue.svg) - Kubernetes ネイティブのジョブキューイングとクォータ管理（SIG Scheduling）（[ソースコード](https://github.com/kubernetes-sigs/kueue)） `Apache-2.0`。
- [Slinky](https://slinky.schedmd.com/) ![](https://shvyac.github.io/b/SlinkyProject/slurm-operator.svg) - Slurm を Kubernetes 上で動かすための SchedMD / NVIDIA 製ツール群（slurm-operator、slurm-bridge、コンテナイメージ）（[ソースコード](https://github.com/SlinkyProject/slurm-operator)） `Apache-2.0`。
- [SkyPilot](https://docs.skypilot.co/) ![](https://shvyac.github.io/b/skypilot-org/skypilot.svg) - バッチジョブ・学習・推論サービングを Kubernetes クラスタや多数のクラウドにまたがって一つのインターフェースで起動・管理できるオープンソースの AI 計算基盤（[ソースコード](https://github.com/skypilot-org/skypilot)） `Apache-2.0`。
- [Kube Batch](https://github.com/kubernetes-retired/kube-batch) ![](https://shvyac.github.io/b/kubernetes-retired/kube-batch.svg) - 高性能ワークロード向けの Kubernetes バッチスケジューラ。アーカイブ済み（後継は Volcano や Kueue） `Apache-2.0`。

## パイプライン
- [Nextflow](https://nextflow.io) ![](https://shvyac.github.io/b/nextflow-io/nextflow.svg) - データ駆動型の計算パイプライン（[ソースコード](https://github.com/nextflow-io/nextflow)） `Apache-2.0`。
- [Snakemake](https://snakemake.github.io/) ![](https://shvyac.github.io/b/snakemake/snakemake.svg) - Python ベースのワークフロー管理システム。Slurm などのクラスタ実行に対応（[ソースコード](https://github.com/snakemake/snakemake)） `MIT`。
- [Parsl](https://parsl-project.org/) ![](https://shvyac.github.io/b/Parsl/parsl.svg) - ノート PC からクラスタ、スーパーコンピュータまでタスクを並列実行できる Python ライブラリ（[ソースコード](https://github.com/Parsl/parsl)） `Apache-2.0`。
- [Cromwell](https://cromwell.readthedocs.io/en/stable/) ![](https://shvyac.github.io/b/broadinstitute/cromwell.svg) - シンプルさとスケーラビリティを重視した科学ワークフローエンジン（[ソースコード](https://github.com/broadinstitute/cromwell)） `BSD-3`。
- [Pegasus](https://pegasus.isi.edu/) ![](https://shvyac.github.io/b/pegasus-isi/pegasus.svg) - 多様な計算基盤へ科学ワークフローを割り当てて実行する、設定可能なシステム（[ソースコード](https://github.com/pegasus-isi/pegasus)） `Apache-2.0`。

## アプリケーション管理
- [Spack](https://spack.io) ![](https://shvyac.github.io/b/spack/spack.svg) - 複数のバージョン・構成・プラットフォーム・コンパイラに対応する柔軟なパッケージマネージャ（[ソースコード](https://github.com/spack/spack)） `other`。
- [EasyBuild](https://easybuild.io/) ![](https://shvyac.github.io/b/easybuilders/easybuild.svg) - 科学技術ソフトウェアを簡単にビルドするためのフレームワーク（[ソースコード](https://github.com/easybuilders/easybuild)） `GPL-2`。

## コンパイラ
- [Nvidia](https://developer.nvidia.com/hpc-compilers) - NVIDIA HPC SDK の Fortran、C/C++ コンパイラ。OpenACC、OpenMP、CUDA に対応 `Proprietary`。
- [Portland Group](https://developer.nvidia.com/hpc-sdk) - 旧 PGI の Fortran、C/C++ コンパイラ。現在は NVIDIA HPC SDK に統合 `Proprietary`。
- [Intel](https://www.intel.com/content/www/us/en/developer/tools/oneapi/hpc-toolkit.html) - Intel oneAPI HPC Toolkit。LLVM ベースの Intel C/C++（icx）と Fortran（ifx）コンパイラを含む `Proprietary`。
- [Cray](https://cpe.ext.hpe.com/docs/) - HPE Cray Programming Environment に含まれる HPE Cray Compiling Environment（CCE） `Proprietary`。
- [GNU](https://gcc.gnu.org/) - 多数の言語に対応する GNU コンパイラコレクション（[ソースコード](https://gcc.gnu.org/git.html)） `GPL-3`。
- [LLVM](https://llvm.org/) ![](https://shvyac.github.io/b/llvm/llvm-project.svg) - モジュール化されたコンパイラとツールチェーン群。Fortran コンパイラ Flang も含む（[ソースコード](https://github.com/llvm/llvm-project)） `Apache-2.0`。

## MPI
- [OpenMPI](https://www.open-mpi.org/) ![](https://shvyac.github.io/b/open-mpi/ompi.svg) - オープンソースの MPI 実装（v5.x は MPI-3.1 に完全準拠し、MPI-4.0 の機能も多数サポート）（[ソースコード](https://github.com/open-mpi/ompi)） `BSD`。
- [MPICH](https://www.mpich.org/) ![](https://shvyac.github.io/b/pmodels/mpich.svg) - 高性能で移植性の高い MPI 標準の実装（[ソースコード](https://github.com/pmodels/mpich)） `other`。
- [MVAPICH](https://mvapich.cse.ohio-state.edu/) - InfiniBand、RoCE などの高速ネットワーク向けにオハイオ州立大学が開発するオープンソース MPI 実装 `BSD`。
- [Intel-MPI](https://www.intel.com/content/www/us/en/developer/tools/oneapi/mpi-library.html) - Intel MPI Library。MPICH ベースの Intel 製 MPI 実装 `other`。
- [mpi4py](https://mpi4py.readthedocs.io/) ![](https://shvyac.github.io/b/mpi4py/mpi4py.svg) - MPI の Python バインディング。任意の MPI 実装上で一対一通信・集団通信を利用できる（[ソースコード](https://github.com/mpi4py/mpi4py)） `BSD-3`。
- [NCCL](https://developer.nvidia.com/nccl) ![](https://shvyac.github.io/b/NVIDIA/nccl.svg) - NVIDIA Collective Communications Library。NVLink・InfiniBand・Ethernet 上で最適化されたマルチ GPU / マルチノードの集団通信（all-reduce、all-gather など）（[ソースコード](https://github.com/NVIDIA/nccl)） `BSD-3`。

## 並列計算
- [ArrayFire](https://arrayfire.org/docs/index.htm) ![](https://shvyac.github.io/b/arrayfire/arrayfire.svg) - 並列アーキテクチャ向けソフトウェア開発を簡単にする汎用テンソルライブラリ（[ソースコード](https://github.com/arrayfire/arrayfire)） `BSD-3`。
- [OpenMP](https://www.openmp.org/) - マルチプラットフォームの共有メモリ並列プログラミングのための API `other`。
- [Kokkos](https://kokkos.org/) ![](https://shvyac.github.io/b/kokkos/kokkos.svg) - CPU と GPU にまたがる C++ の性能可搬性プログラミング・エコシステム（[ソースコード](https://github.com/kokkos/kokkos)） `Apache-2.0 WITH LLVM-exception`。
- [RAJA](https://raja.readthedocs.io/) ![](https://shvyac.github.io/b/llnl/RAJA.svg) - ループレベルの並列化のための LLNL の C++ 性能可搬性レイヤー（[ソースコード](https://github.com/llnl/RAJA)） `BSD-3`。
- [Ray](https://www.ray.io/) ![](https://shvyac.github.io/b/ray-project/ray.svg) - Python と AI ワークロード向けの分散計算エンジン。データ処理・学習・ハイパーパラメータ探索・サービング用ライブラリを備える（[ソースコード](https://github.com/ray-project/ray)） `Apache-2.0`。
- [Dask](https://www.dask.org/) ![](https://shvyac.github.io/b/dask/dask.svg) - NumPy・pandas・任意のタスクグラフをノート PC からクラスタまでスケールさせる Python 並列計算ライブラリ（Slurm や PBS 向けに Dask-Jobqueue あり）（[ソースコード](https://github.com/dask/dask)） `BSD-3`。

## ベンチマーク
- [OSU Benchmarks](https://mvapich.cse.ohio-state.edu/benchmarks/) - オハイオ州立大学が開発した MPI ベンチマーク集 `other`。
- [Intel MPI Benchmarks](https://github.com/intel/mpi-benchmarks) ![](https://shvyac.github.io/b/intel/mpi-benchmarks.svg) - Intel が開発した MPI 性能ベンチマーク集 `other`。
- [HPCC Systems](https://hpccsystems.com/) ![](https://shvyac.github.io/b/hpcc-systems/HPCC-Platform.svg) - ビッグデータ処理・分析のためのオープンソースの超並列計算プラットフォーム（[ソースコード](https://github.com/hpcc-systems/HPCC-Platform)） `other`。
- [LINPACK](https://www.netlib.org/linpack/) - 線形方程式を解く Fortran サブルーチン群。そのベンチマークは HPC の性能指標として使われる `other`。
- [IOzone](https://www.iozone.org/) - ファイルシステムのベンチマークツール `OSS`。
- [IOR](https://ior.readthedocs.io/) ![](https://shvyac.github.io/b/hpc/ior.svg) - 並列ファイルシステムの性能評価に便利なベンチマーク（Interleaved or Random）（[ソースコード](https://github.com/hpc/ior)） `GPL-2`。
- [MDtest](https://ior.readthedocs.io/) ![](https://shvyac.github.io/b/hpc/ior.svg) - ファイルシステムのメタデータ性能を評価する MPI ベースのツール。IOR に同梱（[ソースコード](https://github.com/hpc/ior)） `GPL-2`。
- [FIO](https://fio.readthedocs.io/en/latest/fio_doc.html) ![](https://shvyac.github.io/b/axboe/fio.svg) - カーネルの AIO を利用する高機能なディスクベンチマーク（Flexible I/O）（[ソースコード](https://github.com/axboe/fio)） `GPL-2`。
- [elbencho](https://github.com/breuner/elbencho) ![](https://shvyac.github.io/b/breuner/elbencho.svg) - ファイル・オブジェクト・ブロック向けの分散ストレージベンチマーク。GPU にも対応 `GPL-3`。

## その他
- [OpenOnDemand](https://openondemand.org/) ![](https://shvyac.github.io/b/OSC/ondemand.svg) - どの端末からでもリモートの計算資源を簡単に使えるようにする Web ポータル（[ソースコード](https://github.com/OSC/ondemand)） `MIT`。
- [Open XDMod](https://open.xdmod.org) ![](https://shvyac.github.io/b/ubccr/xdmod.svg) - HPC 資源の管理を支援するオープンソースのメトリクス収集・分析ツール（[ソースコード](https://github.com/ubccr/xdmod/)） `LGPL-3`。
- [Coldfront](https://coldfront.readthedocs.io/en/latest/) ![](https://shvyac.github.io/b/coldfront/coldfront.svg) - HPC 資源の割り当て・報告・研究成果の把握を一元化するオープンソースのリソース割り当てシステム（[ソースコード](https://github.com/coldfront/coldfront)） `GPL-3`。
- [Pavilion2](https://pavilion2.readthedocs.io/) ![](https://shvyac.github.io/b/hpc/pavilion2.svg) - HPC システム向けのテストを実行・分析する Python 3 製フレームワーク（[ソースコード](https://github.com/hpc/pavilion2)） `other`。
- [Reframe](https://reframe-hpc.readthedocs.io/en/stable/) ![](https://shvyac.github.io/b/reframe-hpc/reframe.svg) - HPC システム向けの可搬な回帰テストとベンチマークを記述・実行する Python フレームワーク（[ソースコード](https://github.com/reframe-hpc/reframe)） `BSD-3`。
- [OLCF Test Harness](https://olcf.github.io/olcf-test-harness/) ![](https://shvyac.github.io/b/olcf/olcf-test-harness.svg) - アプリケーション、ツール、システムソフトウェアのテストを自動化（[ソースコード](https://github.com/olcf/olcf-test-harness)） `other`。
- [GoSlmailer](https://github.com/CLIP-HPC/goslmailer) ![](https://shvyac.github.io/b/CLIP-HPC/goslmailer.svg) - Slurm のジョブ通知を Slack、Mattermost、Teams などに届けるドロップイン置き換えツール。

## 性能解析・デバッグ
- [TotalView](https://totalview.io/products/totalview) - HPC アプリケーション向けデバッガ `Proprietary`。
- [Tau](https://www.cs.uoregon.edu/research/tau/home.php) - Fortran、C、C++、UPC、Java、Python の並列プログラムを解析する可搬なプロファイリング・トレースツール `other`。
- [Valgrind](https://www.valgrind.org/) - メモリリークなどを調べるプロファイリングツール（[ソースコード](https://sourceware.org/git/?p=valgrind.git)） `GPL-2`。
- [Paraver](https://tools.bsc.es/paraver) - CEPBA-Tools に含まれる柔軟なトレースデータブラウザ `other`。
- [PAPI](https://icl.utk.edu/papi/) - ハードウェア性能カウンタを扱う性能解析用 API（Performance Application Programming Interface） `other`。
- [HPCToolkit](https://hpctoolkit.org/) - スーパーコンピュータ上の CPU / GPU アプリケーション向けのサンプリングベース性能計測・解析ツール。開発は GitHub から GitLab へ移行（[ソースコード](https://gitlab.com/hpctoolkit/hpctoolkit)） `BSD-3`。
- [Caliper](https://github.com/llnl/Caliper) ![](https://shvyac.github.io/b/llnl/Caliper.svg) - C、C++、Fortran、Python 向けのアノテーション API を備えた LLNL 製の計装・性能プロファイリングライブラリ `BSD-3`。
- [Darshan](https://wordpress.cels.anl.gov/darshan/) ![](https://shvyac.github.io/b/darshan-hpc/darshan.svg) - HPC システム上のアプリケーションの I/O 挙動を記録する軽量・スケーラブルな I/O 特性解析ツール（[ソースコード](https://github.com/darshan-hpc/darshan)） `other`。

## 並列シェル
- [pdsh](https://linux.die.net/man/1/pdsh) ![](https://shvyac.github.io/b/chaos/pdsh.svg) - 複数ホストでコマンドを並列実行する（[ソースコード](https://github.com/chaos/pdsh)） `GPL-2`。
- [ClusterShell](https://clustershell.readthedocs.io/en/latest/intro.html) ![](https://shvyac.github.io/b/clustershell/clustershell.svg) - スケーラブルなクラスタ管理用 Python フレームワーク（[ソースコード](https://github.com/clustershell/clustershell)） `LGPL-2.1`。

## コンテナ
- [Apptainer](https://apptainer.org) ![](https://shvyac.github.io/b/apptainer/apptainer.svg) - オープンソースのコンテナシステム（旧 Singularity）（[ソースコード](https://github.com/apptainer/apptainer)） `BSD`。
- [SingularityCE](https://sylabs.io/docs/) ![](https://shvyac.github.io/b/sylabs/singularity.svg) - Sylabs による Singularity のコミュニティ版。Sylabs は EOL / 開発終了を発表しており、4.6.0（2026 年 10 月）が最後のリリースとなる見込みのため、新規導入では Apptainer を検討（[ソースコード](https://github.com/sylabs/singularity)） `other`。
- [Charliecloud](https://charliecloud.io/) - HPC センター向けにユーザー定義ソフトウェアスタック（UDSS）を提供。開発は GitLab に移行（[ソースコード](https://gitlab.com/charliecloud/charliecloud)） `Apache-2.0`。
- [Docker](https://www.docker.com/) - OS レベルの仮想化でソフトウェアをコンテナとして配布するプラットフォーム `other`。
- [uDocker](https://indigo-dc.github.io/udocker/) ![](https://shvyac.github.io/b/indigo-dc/udocker.svg) - バッチ／対話型システムで root 権限なしに Docker コンテナを実行するユーザーツール（[ソースコード](https://github.com/indigo-dc/udocker)） `Apache-2.0`。
- [Shifter](https://www.nersc.gov/research-and-development/user-defined-images/) ![](https://shvyac.github.io/b/NERSC/shifter.svg) - HPC 向け Linux コンテナ（[ソースコード](https://github.com/NERSC/shifter)） `other`。
- [HPC Container Maker](https://github.com/NVIDIA/hpc-container-maker) ![](https://shvyac.github.io/b/NVIDIA/hpc-container-maker.svg) - コンテナ定義ファイルの生成を簡単にするオープンソースツール `Apache-2.0`。
- [Sarus](https://github.com/eth-cscs/sarus) ![](https://shvyac.github.io/b/eth-cscs/sarus.svg) - HPC 向けの OCI 互換コンテナエンジン `BSD`。
- [Singularity HPC](https://singularity-hpc.readthedocs.io) ![](https://shvyac.github.io/b/singularityhub/singularity-hpc.svg) - コンテナをモジュールとしてインストールできるレジストリ（shpc）（[ソースコード](https://github.com/singularityhub/singularity-hpc)） `MPL 2.0`。
- [Enroot](https://github.com/NVIDIA/enroot) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/NVIDIA/enroot.svg) - コンテナ/OS イメージを非特権サンドボックスに変換するシンプルなツール。Slurm では Pyxis と組み合わせて使われる `Apache-2.0`。
- [Pyxis](https://github.com/NVIDIA/pyxis) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/NVIDIA/pyxis.svg) - 非特権ユーザーが Slurm 上でコンテナ化タスクを実行できる SPANK プラグイン（srun --container-image） `Apache-2.0`。

## 環境管理
- [Lmod](https://lmod.readthedocs.io/en/latest/) ![](https://shvyac.github.io/b/TACC/Lmod.svg) - Lua ベースの Environment Module システム。TCL モジュールの読み込みとソフトウェア階層に対応（[ソースコード](https://github.com/TACC/Lmod)） `other`。
- [Environment Modules](https://modules.readthedocs.io/en/latest/) ![](https://shvyac.github.io/b/envmodules/modules.svg) - ユーザー環境を動的に切り替える（[ソースコード](https://github.com/envmodules/modules)） `GPL-2`。
- [Anaconda](https://www.anaconda.com/) - 科学技術計算向けの Python／R ディストリビューション `other`。
- [Miniforge](https://conda-forge.org/download/) ![](https://shvyac.github.io/b/conda-forge/miniforge.svg) - コミュニティの conda-forge チャネルを既定とする最小構成の conda／mamba インストーラ（[ソースコード](https://github.com/conda-forge/miniforge)） `other`。
- [Mamba](https://mamba.readthedocs.io/en/latest/) ![](https://shvyac.github.io/b/mamba-org/mamba.svg) - conda パッケージマネージャの C++ による再実装（[ソースコード](https://github.com/mamba-org/mamba)） `BSD`。
- [Pixi](https://pixi.sh/) ![](https://shvyac.github.io/b/prefix-dev/pixi.svg) - conda エコシステム上に構築された、高速で再現性の高いプロジェクト・環境マネージャ（Rust 製）（[ソースコード](https://github.com/prefix-dev/pixi)） `BSD-3`。

## 可視化
- [Visit](https://visit-dav.github.io/visit-website/) ![](https://shvyac.github.io/b/visit-dav/visit.svg) - メッシュベースの科学データの可視化・解析ツール（[ソースコード](https://github.com/visit-dav/visit)） `BSD-3`。
- [Paraview](https://www.paraview.org/) ![](https://shvyac.github.io/b/Kitware/ParaView.svg) - VTK を基盤とするオープンソース・マルチプラットフォームのデータ解析・可視化アプリケーション（[ソースコード](https://github.com/Kitware/ParaView)） `BSD-3`。

## 並列ファイルシステム
- [IBM Storage Scale (GPFS)](https://www.ibm.com/products/storage-scale) - IBM の高性能クラスタファイルシステム（旧 GPFS／Spectrum Scale） `Proprietary`。
- [Quobyte](https://www.quobyte.com/) - 高性能ファイルシステム `Proprietary`。
- [Ceph](https://ceph.io/en/) ![](https://shvyac.github.io/b/ceph/ceph.svg) - 分散オブジェクト・ブロック・ファイルストレージ基盤（[ソースコード](https://github.com/ceph/ceph)） `other`。
- [Weka](https://www.weka.io/) - HPC 向けに設計されたファイルシステム `Proprietary`。
- [Lustre/Exascaler](https://www.lustre.org/) - スケーラビリティ、高性能、高可用性を重視したオープンソースの分散並列ファイルシステム（[ソースコード](https://git.whamcloud.com/fs/lustre-release.git)） `other`。
- [BeeGFS](https://www.beegfs.io/) ![](https://shvyac.github.io/b/ThinkParQ/beegfs.svg) - 性能と導入・管理のしやすさを重視した、ハードウェア非依存の POSIX 並列ファイルシステム（[ソースコード](https://github.com/ThinkParQ/beegfs)） `other`。
- [DAOS](https://daos.io/) ![](https://shvyac.github.io/b/daos-stack/daos.svg) - HPC と AI 向けの NVMe ネイティブなオープンソース・ストレージスタック（Distributed Asynchronous Object Storage）（[ソースコード](https://github.com/daos-stack/daos)） `BSD-2-Clause-Patent`。
- [OrangeFS](http://www.orangefs.org/) ![](https://shvyac.github.io/b/waltligon/orangefs.svg) - Linux クラスタ向けの次世代並列ファイルシステム（[ソースコード](https://github.com/waltligon/orangefs)） `other`。
- [MooseFS](https://moosefs.com/) ![](https://shvyac.github.io/b/moosefs/moosefs.svg) - Core Technology が開発するオープンソースの POSIX 準拠分散ファイルシステム（[ソースコード](https://github.com/moosefs/moosefs)） `GPL-2.0`。

## プログラミング言語
- [Julia](https://julialang.org/) ![](https://shvyac.github.io/b/JuliaLang/julia.svg) - 技術計算向けの高水準・高性能な動的言語（[ソースコード](https://github.com/JuliaLang/julia)） `MIT`。
- [Futhark](https://futhark-lang.org/) ![](https://shvyac.github.io/b/diku-dk/futhark.svg) - ML 系の純粋関数型データ並列プログラミング言語（[ソースコード](https://github.com/diku-dk/futhark)） `isc`。
- [Chapel](https://chapel-lang.org/) ![](https://shvyac.github.io/b/chapel-lang/chapel.svg) - 大規模並列計算を生産的に書くためのプログラミング言語（[ソースコード](https://github.com/chapel-lang/chapel)） `Apache-2.0`。

## 監視
### Prometheus ベース
- [Slurm Exporter](https://github.com/vpenso/prometheus-slurm-exporter) ![](https://shvyac.github.io/b/vpenso/prometheus-slurm-exporter.svg) - Slurm の性能メトリクスを出力する Prometheus エクスポーター `GPL-3.0`。
- [Slurm Exporter (Rivos)](https://github.com/rivosinc/prometheus-slurm-exporter) ![](https://shvyac.github.io/b/rivosinc/prometheus-slurm-exporter.svg) - スケジューラの主要メトリクスを Prometheus に出力する、活発にメンテナンスされている Slurm エクスポーター `Apache-2.0`。
- [Slurm Exporter](https://github.com/ubccr/slurm-exporter) ![](https://shvyac.github.io/b/ubccr/slurm-exporter.svg) - REST API を使う Prometheus 向け Slurm エクスポーター `GPL-3.0`。
- [Infiniband Exporter](https://github.com/treydock/infiniband_exporter) ![](https://shvyac.github.io/b/treydock/infiniband_exporter.svg) - InfiniBand スイッチと HCA のカウンタを収集 `Apache-2.0`。
- [Cgroup Exporter](https://github.com/treydock/cgroup_exporter) ![](https://shvyac.github.io/b/treydock/cgroup_exporter.svg) - cgroup のメトリクスを出力 `Apache-2.0`。
- [Cgroup Exporter](https://github.com/phpHavok/cgroups_exporter) ![](https://shvyac.github.io/b/phpHavok/cgroups_exporter.svg) - cgroup 単位のメトリクスを出力する Prometheus エクスポーター `unknown`。
- [GPFS Exporter](https://github.com/treydock/gpfs_exporter) ![](https://shvyac.github.io/b/treydock/gpfs_exporter.svg) - GPFS ファイルシステムのメトリクスを収集 `Apache-2.0`。
- [Lustre Exporter](https://github.com/GSI-HPC/lustre_exporter) ![](https://shvyac.github.io/b/GSI-HPC/lustre_exporter.svg) - Lustre 並列ファイルシステム用の Prometheus エクスポーター `GPL-3.0`。
- [DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter) ![](https://shvyac.github.io/b/NVIDIA/dcgm-exporter.svg) - DCGM を利用する NVIDIA GPU メトリクスの Prometheus エクスポーター `Apache-2.0`。

## 学術誌
- [Journal of Super Computing](https://www.springer.com/journal/11227) - 高性能計算機の設計・解析・利用に関する国際学術誌。

## ポッドキャスト
- [This week in HPC](https://www.intersect360.com/media/podcasts/) - Intersect360 Research の Addison Snell と HPCwire の Tiffany Trader が毎週の HPC ニュースを解説。
- [Exascale Project](https://www.exascaleproject.org/podcast/) - ECP のポッドキャスト「Let's Talk Exascale」。Exascale Computing Project は 2024 年に終了し、エピソードはアーカイブとして公開中。
- [@HPCpodcast](https://insidehpc.com/category/resources/hpc-podcast/) - Shahin Khan と Doug Black がスーパーコンピューティング技術とその応用・市場・政策を語る。

## ブログ・ニュース
- [HPCWire](https://www.hpcwire.com/) - 1987 年から世界最速のコンピュータとそれを運用する人々を伝えるニュースサイト。
- [InsideHPC](https://insidehpc.com/) - HPC と AI のコミュニティを網羅的に報じる国際的なメディア。
- [The Next Platform](https://www.nextplatform.com/category/hpc/) - 大企業、スパコンセンター、ハイパースケールデータセンター、パブリッククラウドのハイエンド計算を深掘り。
- [The Register HPC](https://www.theregister.com/hpc) - 大手のエンタープライズ IT ニュースサイト The Register の HPC カテゴリ。
- [HPC at Dell](http://hpcatdell.com) - Dell による HPC のナレッジベース記事。

## カンファレンス

- [Pearc](https://pearc.acm.org/) - Practice & Experience in Advanced Research Computing。
- [Supercomputing (SC)](https://supercomputing.org/) - HPC、ネットワーク、ストレージ、解析の国際会議（米国）。
- [Supercomputing International (ISC)](https://www.isc-hpc.com/) - HPC の国際会議（欧州）。
- [CCGrid](https://dl.acm.org/conference/ccgrid) - クラスタ・クラウド・インターネットコンピューティングに関する IEEE／ACM 国際シンポジウム。
- [IEEE-HPEC](https://ieee-hpec.org/) - IEEE High Performance Embedded Computing。
- [Hot Chips](https://hotchips.org) - 高性能マイクロプロセッサと関連回路に関する半導体業界の主要会議。
- [Hot Interconnects](https://hoti.org) - あらゆる規模の相互接続ネットワークのソフトウェア設計と実装に関する IEEE 会議。
- [ESSA](https://sites.google.com/view/essa-2024/) - 超大規模ストレージと解析のワークショップ（2024 年版サイト）。
- [IEEE-IPDPS](https://www.ipdps.org/) - IEEE 国際並列分散処理シンポジウム。
- [ESPM2 Workshop](http://nowlab.cse.ohio-state.edu/espm2/) - 超大規模プログラミングモデルとミドルウェアの国際ワークショップ（SC23 併催の 2023 年版ページ）。
- [LCI Workshops](https://linuxclustersinstitute.org/workshops/) - Linux Clusters Institute による、計算クラスタの導入と利用のための教育・技術トレーニング。
- [HPC Carpentry](https://www.hpc-carpentry.org/) - HPC の基本スキルを教える講座。

## Web サイト

- [Top500](https://top500.org) - 世界で最も強力な計算機システム 500 台をランキングし詳細を紹介。
- [LLNL HPC Tutorials](https://hpc-tutorials.llnl.gov/) ![](https://shvyac.github.io/b/llnl/HPC-Tutorials.svg) - ローレンス・リバモア国立研究所による、並列計算、MPI、OpenMP、POSIX スレッド、Slurm の無料チュートリアル（[ソースコード](https://github.com/llnl/HPC-Tutorials)）。

## ユーザーグループ
- [MVAPICH](https://mug.mvapich.cse.ohio-state.edu/) - 利用者、管理者、研究者、エンジニア、学生が MVAPICH の知見を共有する MUG カンファレンス。
- [Slurm](https://slurm.schedmd.com/slurm_ug_agenda.html) - 年次の Slurm ユーザーグループ会議。

## コントリビューション

コントリビューションのガイドラインは [contributing.md](contributing.md) を参照してください。可能なら `README.md` と `README.ja.md` の両方を更新してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
