---
title: "再開時のLUAスクリプト実行"
---
# 再開時のLUAスクリプト実行 {#on-resume-lua-script-execution}
再開レンダリングの開始時に再開可能な画像ファイルのデータが読み込まれた直後に実行するLUAスクリプトを定義することができます。再開レンダーが正常に開始された場合も、エラーによって通常の再開不可能なレンダリングに切り替わった場合も、スクリプトは実行されます。実行するスクリプトは、次の設定で定義します。
```lua
["on_resume_script"] = <filename>
```
デフォルト値は空で、再開時スクリプト機能は無効になっています。

定義したLUAスクリプトは、新たに構築されたLUA実行環境(lua_State)で実行されます。RDLAパーサやチェックポイント後のスクリプト実行など、ほかのLUA環境に内部からアクセスする方法はありません。

このLUAスクリプトは単独で実行され、実行が完了するまでMCRTスレッドはすべて停止します。再開時スクリプトで非常に時間のかかるタスクを実行する場合は、この点に注意してください。

MoonRayは、再開に関する情報をLUAのグローバル変数に渡します。すべての情報は"resume"という名前の連想配列に格納され、スクリプトからグローバル変数"resume"を介して取得できます。

注: 再開時スクリプトで"os.exit()"を *使用しないでください*。`moonray`がクラッシュします。

## 再開時スクリプトのLUAグローバル変数 {#on-resume-script-lua-global-variables}

連想配列名 = "resume"

**連想配列項目(=要素)名** | **型** | **説明**
---------- | ---------- | ----------
resumeStartStatus | bool | 再開開始条件の結果
resumeFiles	| 文字列配列 | 再開レンダーで使用するすべての再開可能ファイル名
resumeParam | 辞書 | 再開開始条件(resumeParam辞書の詳細は下記を参照)
resumeHistory | 辞書の配列 | 再開可能な画像ファイルのメタデータに含まれるresumeHistory情報

resumeParam辞書のLUAグローバルパラメータ名と説明

**連想配列項目(=要素)名** | **型** | **説明**
---------- | ---------- | ----------
progressCheckpointTileSamples | int | 再開開始タイルのサンプル数
AovFilterNumConsistentSample | int | AovFilterNumConsistentのサンプル数
サンプリング | 文字列 | 再開時のサンプリングモード。"uniform"または"adaptive"
adaptiveSampleParameters | float[3]	| アダプティブサンプルのパラメータ。<br>[0] = アダプティブサンプルの最小値。<br>[1] = アダプティブサンプルの最大値。<br>[2] = アダプティブターゲットエラー。


## 再開時スクリプトのLUAグローバル変数の例 {#example-of-on-resume-script-lua-global-variables}
再開時スクリプトのLUAグローバル変数の例を示します。 

均一サンプリング用のLUAグローバル変数の例
```lua
resume = {
    resumeStartStatus = true, -- result of resume status
    resumeFiles = { -- which file we are using for resume file(s)
        "/usr/pic1/tkato/MOONRAY-3595-onResumeScript/work/resume0.exr",
        "/usr/pic1/tkato/MOONRAY-3595-onResumeScript/work/resume1.exr"
    },
    resumeParam = {
        progressCheckpointTileSamples = 832
        AovFilterNumConsistentSamples = 64
        sampling = "uniform"
    },
    resumeHistory = {
        history = { -- resume history info from exr metadata
            execEnv = {
                hostname = "pearldiva.gld.dreamworks.net",
                numberOfThreads = 36,
                UTCOffsetHours = -8.0
            },
            timingSummary = {
                checkpointTotal = 3,
                checkpointAverageSec = 0.0092080002650619,
                renderPrepSec = 0.77061098814011,
                mcrtSec = 20.910980224609,
                checkpointSec = 0.018415000289679
            },
            sampling = {
                samplingType = "UNIFORM",
                minSamples = 64,
                maxSamples = 64,
                sampleResult = {
                    PixelSamples = 2995200,
                    bsdfSamples = 249533116
                    bssrdfSamples = 0,
                    lightSamples = 229721923,
                    totalSamples = 482250239,
                }
            },
            timingDetail = {
                startTileSamplesId = 0,
                bgCheckpointWrite = true,
                procStartTime = {
                    sec = 1614881470,
                    usec = 403882,
                    date = "2021/Mar/4 Thu 10:11:10:403"
                },
                frameStartTime = {
                    sec = 1614881470,
                    usec = 447255,
                    date = "2021/Mar/4 Thu 10:11:10:447"
                },
                MCRT {
                    { -- MCRT[1], 1st stint
                        stint = 0,
                        endTileSamplesId = 63,
                        MCRTStartTime = {
                            sec = 1614881471,
                            usec = 217866,
                            date = "2021/Mar/4 Thu 10:11:11:217"
                        },
                        MCRTEndTime = {
                            sec = 1614881473,
                            usec = 164637,
                            date = "2021/Mar/4 Thu 10:11:13:164"
                        }
                    },
                    { -- MCRT[2], 2nd stint
                        stint = 1,
                        endTileSamplesId = 447,
                        MCRTStartTime = {
                            sec = 1614881473,
                            usec = 172278,
                            date = "2021/Mar/4 Thu 10:11:13:172"
                        },
                        MCRTEndTime = {
                            sec = 1614881482,
                            usec = 723726,
                            date = "2021/Mar/4 Thu 10:11:22:723"
                        }
                    },
                    { -- MCRT[3], 3rd stint
                        stint = 2,
                        endTileSamplesId = 831,
                        MCRTStartTime = {
                            sec = 1614881482,
                            usec = 734500,
                            date = "2021/Mar/4 Thu 10:11:22:734"
                        },
                        MCRTEndTime = {
                            sec = 1614881492,
                            usec = 147263,
                            date = "2021/Mar/4 Thu 10:11:32:147"
                        }
                    }
                }
            }
        }
    }
}
```

アダプティブサンプリング用のLUAグローバル変数の例
```lua
resume = {
    resumeStartStatus = true, -- result of resume status
    resumeFiles = { -- which file we are using for resume file(s)
        "/usr/pic1/tkato/MOONRAY-3595-onResumeScript/work/resume0.exr",
        "/usr/pic1/tkato/MOONRAY-3595-onResumeScript/work/resume1.exr"
    },
    resumeParam = {
        progressCheckpointTileSamples = 9920,
        AovFilterNumConsistentSamples = 4,
        sampling = "adaptive",
        adaptiveSampleParameters = {
            4.0,
            4096.0,
            6.0000004768372
        }
    },
    resumeHistory = {
        history = { -- resume history info from exr metadata
            execEnv = {
                hostname = "pearldiva.gld.dreamworks.net",
                numberOfThreads = 36,
                UTCOffsetHours = -8.0
            },
            timingSummary = {
                checkpointTotal = 2,
                checkpointAverageSec = 0.0081120003014803,
                renderPrepSec = 0.71837097406387,
                mcrtSec = 108.80061340332,
                checkpointSec = 0.0081120003014803
            },
            sampling = {
                samplingType = "ADAPTIVE",
                adaptiveTargetError = 6.0,
                minSamples = 4,
                maxSamples = 4096,
                sampleResult = {
                    PixelSamples = 15697448,
                    bsdfSamples = 1293230538,
                    bssrdfSamples = 0,
                    lightSamples = 1209119177,
                    totalSamples = -1776920133
                }
            },
            timingDetail = {
                startTileSamplesId = 0,
                bgCheckpointWrite = true,
                procStartTime = {
                    sec = 1614883251,
                    usec = 826812,
                    date = "2021/Mar/4 Thu 10:40:51:826"
                },
                frameStartTime = {
                    sec = 1614883251,
                    usec = 867073,
                    date = "2021/Mar/4 Thu 10:40:51:867"
                },
                MCRT = {
                    { -- MCRT[1], 1st stint
                        stint = 0,
                        endTileSamplesId = 63,
                        MCRTStartTime = {
                            sec = 1614883252,
                            usec = 585444,
                            date = "2021/Mar/4 Thu 10:40:52:585"
                        },
                        MCRTEndTime = {
                            sec = 1614883254,
                            usec = 520904,
                            date = "2021/Mar/4 Thu 10:40:54:520"
                        }
                    },
                    { -- MCRT[2], 2nd stint
                        stint = 1,
                        endTileSamplesId = 9919,
                        MCRTStartTime = {
                            sec = 1614883254,
                            usec = 529016,
                            date = "2021/Mar/4 Thu 10:40:54:529"
                        },
                        MCRTEndTime = {
                            sec = 1614883361,
                            usec = 394167,
                            date = "2021/Mar/4 Thu 10:42:41:394"
                        }
                    }
                }
            }
        }
    }
}
```

再開に失敗し、通常の再開不可レンダリングにフォールバックした場合のLUAグローバル変数の例
```lua
resume = {
    resumeStartStatus = false
}
```

