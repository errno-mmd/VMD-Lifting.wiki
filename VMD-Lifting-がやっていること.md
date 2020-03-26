ニューラルネットワーク等を用いて写真や動画に写っている人のポーズを推定する技術(Pose Estimation)は近年盛んに研究されており、OpenPose や VNect など多くの論文が発表されています。Denis Tome' らによる Lifting from the Deep ( https://github.com/DenisTome/Lifting-from-the-Deep-release )もその中の一つであり、写真に写った人のポーズを推定します。

この Lifting from the Deep で推定したポーズを MikuMikuDance (MMD) で用いられるVMD形式で出力するプログラムである VMD-Lifting ( https://github.com/errno-mmd/VMD-Lifting )を作りました。VMD-Lifting は、Lifting from the Deepにより推定された関節（joint）の位置を元に、ボーンの角変位を計算し、それをVMDフォーマットのファイルに出力します。

出力結果の例を下図に示します。左が元の写真、中央がLifting from the Deepにより推定された関節の位置、右がVMD-Liftingの出力したVMDファイルをMMDに読ませた結果です。（写真は https://www.pexels.com/ および http://stokpic.com より）
