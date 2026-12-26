# vllm-ascend Nightly Image Build CI 错误报告（2026-12-24 ~ 2026-12-25）

> 统计范围：15 个失败 CI attempt（已排除 #369 / run 50848143247）；涉及 7 个 run（#385、#387、#388、#392、#394、#395、#396）。
> 数据来源：GitHub Actions API / job logs；以下时间均为 UTC。
> 说明：每个 CI 的日志均按失败 job 单独列出，内容为关键错误行节选；完整日志见各 job 链接。

## 1. 总览

### 1.1 按 attempt 统计

| 类别 | 数量 | 对应 CI |
|---|---:|---|
| 纯 pip | 12 | CI-03、CI-05 ~ CI-15 |
| yum + pip（同一 attempt 内不同 job 分别失败） | 3 | CI-01、CI-02、CI-04 |
| 纯 yum | 0 | — |

### 1.2 按失败 job 统计

15 个失败 attempt 共包含 **35 条失败 job 记录**：

| 问题类别 | 失败 job 数 | 对应 CI |
|---|---:|---|
| yum / metalink repomd 校验不匹配 | 2 | CI-02（#395 att1：310p-openeuler arm64）、CI-04（#392 att1：a5-openeuler amd64） |
| yum / 元数据或包下载失败 | 2 | CI-01（#396 att1：a2-openeuler amd64、a5-openeuler arm64） |
| pip / triton 3.6.0 aarch64 下载 0 字节 | 15 | CI-05 ~ CI-15（#388 att1-4、#387 att1-4、#385 att1-3 的 arm64 job） |
| pip / torch 2.13.0+cpu x86_64 哈希不匹配 | 6 | CI-01（a3-openeuler amd64）、CI-02（310p-ubuntu/a3-ubuntu/a5-openeuler amd64）、CI-03（310p-ubuntu amd64）、CI-04（a5-ubuntu amd64） |
| collect-build-info 下游失败 | 10 | CI-01、CI-02、CI-03、CI-09、CI-10、CI-11、CI-12、CI-13、CI-14、CI-15 |
| **合计** | **35** | |

说明：collect-build-info 的失败是缺少对应失败构建的发布报告，属于下游连带失败，不是独立根因；CI-04（#392）的 collect job 为 skipped（未失败）。

> **计数口径（避免 3/4 混淆）**：yum 失败 job 共 **4 条**：CI-02（#395 att1，1 条）、CI-04（#392 att1，1 条）、CI-01（#396 att1，2 条）。含 yum 失败的 attempt 共 **3 个**：CI-01、CI-02、CI-04；这 3 个 attempt 都同时包含 pip 失败 job，因此“纯 yum”attempt 为 **0**。同事报告覆盖 #395 的 1 条，漏报 3 条（#392 1 条 + #396 2 条）。

### 1.3 15 个 CI 一览

| # | 链接 | Run | attempt | 类别 | 失败 job（根因） |
|---|---|---|---:|---|---|
| CI-01 | [run 51844829169 / attempt 1](https://github.com/vllm-project/vllm-ascend/actions/runs/51844829169/attempts/1) | #396 | 1 | yum + pip | yum：a2-openeuler amd64、a5-openeuler arm64；pip：a3-openeuler amd64 |
| CI-02 | [run 51810851863 / attempt 1](https://github.com/vllm-project/vllm-ascend/actions/runs/51810851863/attempts/1) | #395 | 1 | yum + pip | yum：310p-openeuler arm64；pip：310p-ubuntu amd64、a3-ubuntu amd64、a5-openeuler amd64 |
| CI-03 | [run 51799285556 / attempt 1](https://github.com/vllm-project/vllm-ascend/actions/runs/51799285556/attempts/1) | #394 | 1 | pip | pip：310p-ubuntu amd64 |
| CI-04 | [run 51775867229 / attempt 1](https://github.com/vllm-project/vllm-ascend/actions/runs/51775867229/attempts/1) | #392 | 1 | yum + pip | yum：a5-openeuler amd64；pip：a5-ubuntu amd64 |
| CI-05 | [run 51631072726 / attempt 1](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/1) | #388 | 1 | pip | pip：310p-openeuler arm64、a5-ubuntu arm64 |
| CI-06 | [run 51631072726 / attempt 2](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/2) | #388 | 2 | pip | pip：a5-ubuntu arm64 |
| CI-07 | [run 51631072726 / attempt 3](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/3) | #388 | 3 | pip | pip：a5-ubuntu arm64 |
| CI-08 | [run 51631072726 / attempt 4](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/4) | #388 | 4 | pip | pip：a5-ubuntu arm64 |
| CI-09 | [run 51617951868 / attempt 1](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/1) | #387 | 1 | pip | pip：310p-openeuler arm64、a5-openeuler arm64、a2-ubuntu arm64 |
| CI-10 | [run 51617951868 / attempt 2](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/2) | #387 | 2 | pip | pip：a2-ubuntu arm64 |
| CI-11 | [run 51617951868 / attempt 3](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/3) | #387 | 3 | pip | pip：a2-ubuntu arm64 |
| CI-12 | [run 51617951868 / attempt 4](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/4) | #387 | 4 | pip | pip：a2-ubuntu arm64 |
| CI-13 | [run 51590213010 / attempt 1](https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/attempts/1) | #385 | 1 | pip | pip：310p-openeuler arm64、a3-ubuntu arm64 |
| CI-14 | [run 51590213010 / attempt 2](https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/attempts/2) | #385 | 2 | pip | pip：310p-openeuler arm64 |
| CI-15 | [run 51590213010 / attempt 3](https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/attempts/3) | #385 | 3 | pip | pip：310p-openeuler arm64 |

> 注：除 #387（CI-09 ~ CI-12）最终仍为 failure 外，其余 run（#385、#388、#392、#394、#395、#396）的失败 attempt 均在后续 attempt 恢复成功。

---

## 2. 每个 CI 的报错日志

### CI-01：run 51844829169 / attempt 1（#396，releases/v0.35.0rc）— yum + pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51844829169/attempts/1

- yum 失败 job：a2-openeuler amd64（job 160283858435）；a5-openeuler arm64（job 160283858204）
- pip 失败 job：a3-openeuler amd64（job 160283858320）
- collect 下游失败 job：job 160302486558

#### a2-openeuler amd64（job 160283858435，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51844829169/job/160283858435)）— yum / 元数据下载失败（filelists 404/503/partial）

```text
2026-12-25T20:49:52.2222054Z #11 459.8 Errors during downloading metadata for repository 'update':
2026-12-25T20:49:52.2222948Z #11 459.8   - Status code: 404 for https://repo.openeuler.org/openEuler-24.03-LTS-SP4/update/x86_64/repodata/3cc8fa5d7d2ad4fdc153b39ee1bbffee26ba5a802d2818121514dca00662c2fe-filelists.xml.gz (IP: 10.89.5.125)
2026-12-25T20:49:52.2224186Z #11 459.8   - Status code: 503 for https://repo.openeuler.openatom.cn/openEuler-24.03-LTS-SP4/update/x86_64/repodata/3cc8fa5d7d2ad4fdc153b39ee1bbffee26ba5a802d2818121514dca00662c2fe-filelists.xml.gz (IP: 10.89.5.125)
2026-12-25T20:49:52.2225574Z #11 459.8   - Curl error (18): Transferred a partial file for https://repo.openeuler.openatom.cn/openEuler-24.03-LTS-SP4/update/x86_64/repodata/3cc8fa5d7d2ad4fdc153b39ee1bbffee26ba5a802d2818121514dca00662c2fe-filelists.xml.gz [transfer closed with 26928779 bytes remaining to read]
2026-12-25T20:49:52.2228258Z #11 459.9 Error: Failed to download metadata for repo 'update': Yum repo downloading error: Downloading error(s): repodata/3cc8fa5d7d2ad4fdc153b39ee1bbffee26ba5a802d2818121514dca00662c2fe-filelists.xml.gz - Cannot download, all mirrors were already tried without success
```

#### a5-openeuler arm64（job 160283858204，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51844829169/job/160283858204)）— yum / 包下载失败（perl-libs 404）

```text
2026-12-25T20:46:16.9319149Z #11 90.90 [MIRROR] perl-libs-5.38.0-22.oe2403sp4.aarch64.rpm: Curl error (28): Timeout was reached for https://repo.openeuler.openatom.cn/openEuler-24.03-LTS-SP4/update/aarch64/Packages/perl-libs-5.38.0-22.oe2403sp4.aarch64.rpm [Operation too slow. Less than 1000 bytes/sec transferred the last 30 seconds]
2026-12-25T20:46:46.9341340Z #11 120.9 [MIRROR] perl-libs-5.38.0-22.oe2403sp4.aarch64.rpm: Curl error (28): Timeout was reached for https://repo.openeuler.openatom.cn/openEuler-24.03-LTS-SP4/update/aarch64/Packages/perl-libs-5.38.0-22.oe2403sp4.aarch64.rpm [Operation too slow. Less than 1000 bytes/sec transferred the last 30 seconds]
2026-12-25T20:47:17.1143378Z #11 151.1 [MIRROR] perl-libs-5.38.0-22.oe2403sp4.aarch64.rpm: Status code: 404 for https://repo.openeuler.org/openEuler-24.03-LTS-SP4/update/aarch64/Packages/perl-libs-5.38.0-22.oe2403sp4.aarch64.rpm (IP: 10.89.1.77)
2026-12-25T20:47:17.2199771Z #11 151.2 [FAILED] perl-libs-5.38.0-22.oe2403sp4.aarch64.rpm: No more mirrors to try - All mirrors were already tried without success
2026-12-25T20:47:17.2202353Z #11 151.2 Error: Error downloading packages:
2026-12-25T20:47:17.2203023Z #11 151.2   perl-libs-4:5.38.0-22.oe2403sp4.aarch64: Cannot download, all mirrors were already tried without success
```

#### a3-openeuler amd64（job 160283858320，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51844829169/job/160283858320)）— pip / torch 2.13.0+cpu x86_64 wheel 哈希不匹配

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-25T20:44:09.0076481Z #15 123.1       Downloading torch-2.13.0%2Bcpu-cp312-cp312-manylinux_2_28_x86_64.whl (191.8 MB)
2026-12-25T20:44:09.0081942Z #15 123.1       ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-25T20:44:09.0082487Z #15 123.1           unknown package:
2026-12-25T20:44:09.0082769Z #15 123.1               Expected sha256 4ca4a9394b0c771238a4f73590fdbbc4debad85ed0fa63d026ae1b085da7d6e2
2026-12-25T20:44:09.0083125Z #15 123.1                    Got        2b448aba3424238f822d6121c583894a3d880674c00f35251f7b69d101903b15
2026-12-25T20:44:09.0084265Z #15 123.1 ERROR: Failed to build 'file:///vllm-workspace/vllm-ascend' when installing build dependencies
```

#### collect-build-info（job 160302486558）— 下游失败

```text
2026-12-25T21:29:43.0996056Z ValueError: Missing published image reports: [('base', 'a2', 'openeuler'), ('base', 'a3', 'openeuler'), ('base', 'a5', 'openeuler'), ('nightly', 'a2', 'openeuler'), ('nightly', 'a3', 'openeuler'), ('nightly', 'a5', 'openeuler')]
```

### CI-02：run 51810851863 / attempt 1（#395，releases/v0.34.0）— yum + pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51810851863/attempts/1

- yum 失败 job：310p-openeuler arm64（job 160175435676）
- pip 失败 job：310p-ubuntu amd64（job 160175435621）；a3-ubuntu amd64（job 160175435781）；a5-openeuler amd64（job 160175435730）
- collect 下游失败 job：job 160196954851

#### 310p-openeuler arm64（job 160175435676，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51810851863/job/160175435676)）— yum / metalink repomd 校验不匹配

```text
2026-12-25T16:07:12.3140645Z #10 27.95 Errors during downloading metadata for repository 'update':
2026-12-25T16:07:12.3142496Z #10 27.95   - Downloading successful, but checksum doesn't match. Calculated: cd39aaf999838d17ac324d784ca04f9c9bb15ab85f0dd809edc02d90e17ecfb6b584aa6ea8264b3545064c3ec61aa0e64136e99e7a42b2e83a296e58c3590503(sha512)  Expected: 490c38df3b882309965e76be2a5032b202587f7928a0f73e77abec6a0f81225e0a36476beb847f98fb805fb54b993f6b112ae27233a209ddf6c20123acf992b0(sha512) 
2026-12-25T16:07:12.3144776Z #10 27.95 Error: Failed to download metadata for repo 'update': Cannot download repomd.xml: Cannot download repodata/repomd.xml: All mirrors were tried
2026-12-25T16:07:12.3205510Z #10 28.02 - GET https://mirrors.openeuler.org/metalink?repo=24.03LTS_SP4/update&arch=aarch64 -> 200
```

#### 310p-ubuntu amd64（job 160175435621，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51810851863/job/160175435621)）— pip / torch 2.13.0+cpu x86_64 wheel 哈希不匹配

```text
2026-12-25T16:14:33.3260302Z #14 125.5       Downloading torch-2.13.0%2Bcpu-cp312-cp312-manylinux_2_28_x86_64.whl (191.8 MB)
2026-12-25T16:14:33.3265532Z #14 125.5       ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-25T16:14:33.3266302Z #14 125.5           unknown package:
2026-12-25T16:14:33.3266571Z #14 125.5               Expected sha256 4ca4a9394b0c771238a4f73590fdbbc4debad85ed0fa63d026ae1b085da7d6e2
2026-12-25T16:14:33.3266917Z #14 125.5                    Got        2b448aba3424238f822d6121c583894a3d880674c00f35251f7b69d101903b15
2026-12-25T16:14:33.3268022Z #14 125.5 ERROR: Failed to build 'file:///vllm-workspace/vllm-ascend' when installing build dependencies
```

#### a3-ubuntu amd64（job 160175435781，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51810851863/job/160175435781)）— pip / torch 2.13.0+cpu x86_64 wheel 哈希不匹配

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-25T16:14:33.3195909Z #14 125.5       Downloading torch-2.13.0%2Bcpu-cp312-cp312-manylinux_2_28_x86_64.whl (191.8 MB)
2026-12-25T16:14:33.3201433Z #14 125.5       ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-25T16:14:33.3201975Z #14 125.5           unknown package:
2026-12-25T16:14:33.3202254Z #14 125.5               Expected sha256 4ca4a9394b0c771238a4f73590fdbbc4debad85ed0fa63d026ae1b085da7d6e2
2026-12-25T16:14:33.3202611Z #14 125.5                    Got        2b448aba3424238f822d6121c583894a3d880674c00f35251f7b69d101903b15
2026-12-25T16:14:33.3203842Z #14 125.5 ERROR: Failed to build 'file:///vllm-workspace/vllm-ascend' when installing build dependencies
```

#### a5-openeuler amd64（job 160175435730，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51810851863/job/160175435730)）— pip / torch 2.13.0+cpu x86_64 wheel 哈希不匹配

```text
2026-12-25T16:15:04.6803210Z #14 113.4       Downloading torch-2.13.0%2Bcpu-cp312-cp312-manylinux_2_28_x86_64.whl (191.8 MB)
2026-12-25T16:15:04.6808450Z #14 113.4       ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-25T16:15:04.6809078Z #14 113.4           unknown package:
2026-12-25T16:15:04.6809348Z #14 113.4               Expected sha256 4ca4a9394b0c771238a4f73590fdbbc4debad85ed0fa63d026ae1b085da7d6e2
2026-12-25T16:15:04.6809697Z #14 113.4                    Got        2b448aba3424238f822d6121c583894a3d880674c00f35251f7b69d101903b15
2026-12-25T16:15:04.6810806Z #14 113.4 ERROR: Failed to build 'file:///vllm-workspace/vllm-ascend' when installing build dependencies
```

#### collect-build-info（job 160196954851）— 下游失败

```text
2026-12-25T16:54:43.5475970Z ValueError: Missing published image reports: [('base', '310p', 'openeuler'), ('base', '310p', 'ubuntu'), ('base', 'a3', 'ubuntu'), ('base', 'a5', 'openeuler'), ('nightly', '310p', 'openeuler'), ('nightly', '310p', 'ubuntu'), ('nightly', 'a3', 'ubuntu'), ('nightly', 'a5', 'openeuler')]
```

### CI-03：run 51799285556 / attempt 1（#394，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51799285556/attempts/1

- pip 失败 job：310p-ubuntu amd64（job 160138577676）
- collect 下游失败 job：job 160160173223

#### 310p-ubuntu amd64（job 160138577676，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51799285556/job/160138577676)）— pip / torch 2.13.0+cpu x86_64 wheel 哈希不匹配

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-25T14:35:01.4746998Z #14 120.2       Downloading torch-2.13.0%2Bcpu-cp312-cp312-manylinux_2_28_x86_64.whl (191.8 MB)
2026-12-25T14:35:01.4752146Z #14 120.2       ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-25T14:35:01.4752671Z #14 120.2           unknown package:
2026-12-25T14:35:01.4752932Z #14 120.2               Expected sha256 4ca4a9394b0c771238a4f73590fdbbc4debad85ed0fa63d026ae1b085da7d6e2
2026-12-25T14:35:01.4753272Z #14 120.2                    Got        2b448aba3424238f822d6121c583894a3d880674c00f35251f7b69d101903b15
2026-12-25T14:35:01.4754471Z #14 120.2 ERROR: Failed to build 'file:///vllm-workspace/vllm-ascend' when installing build dependencies
```

#### collect-build-info（job 160160173223）— 下游失败

```text
2026-12-25T15:20:46.2537549Z ValueError: Missing published image reports: [('base', '310p', 'ubuntu'), ('nightly', '310p', 'ubuntu')]
```

### CI-04：run 51775867229 / attempt 1（#392，main）— yum + pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51775867229/attempts/1

- yum 失败 job：a5-openeuler amd64（job 160063861069）
- pip 失败 job：a5-ubuntu amd64（job 160063860958）

#### a5-openeuler amd64（job 160063861069，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51775867229/job/160063861069)）— yum / metalink repomd 校验不匹配

```text
2026-12-25T11:25:57.2078882Z #10 726.6 Errors during downloading metadata for repository 'update-source':
2026-12-25T11:25:57.2080344Z #10 726.6   - Downloading successful, but checksum doesn't match. Calculated: 303c66d6cafc78d98fa4e2e62784171e0601d18521797db9f5bc553d37f87db3f1fc0fcd4b2f76fd96d683951de755b6f8e8b7333d9c02cf9b92f91e3ee9ed3a(sha512)  Expected: 81eb6e79d088c5167f98bd980aac8247813eec76222adac2b5ed299e16df36189e3ccd8b6e8b13440893c49e815978ce681a4b7ac99f4b17645570b8217053de(sha512) 
2026-12-25T11:25:57.2082100Z #10 726.6 Error: Failed to download metadata for repo 'update-source': Cannot download repomd.xml: Cannot download repodata/repomd.xml: All mirrors were tried
2026-12-25T11:25:57.2120510Z #10 726.7 - GET https://mirrors.openeuler.org/metalink?repo=24.03LTS_SP4/update&arch=source -> 200
```

#### a5-ubuntu amd64（job 160063860958，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51775867229/job/160063860958)）— pip / torch 2.13.0+cpu x86_64 wheel 哈希不匹配

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-25T11:16:34.2583844Z #14 149.5       Downloading torch-2.13.0%2Bcpu-cp312-cp312-manylinux_2_28_x86_64.whl (191.8 MB)
2026-12-25T11:16:34.2589180Z #14 149.5       ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-25T11:16:34.2589719Z #14 149.5           unknown package:
2026-12-25T11:16:34.2589987Z #14 149.5               Expected sha256 4ca4a9394b0c771238a4f73590fdbbc4debad85ed0fa63d026ae1b085da7d6e2
2026-12-25T11:16:34.2590402Z #14 149.5                    Got        2b448aba3424238f822d6121c583894a3d880674c00f35251f7b69d101903b15
2026-12-25T11:16:34.2591493Z #14 149.5 ERROR: Failed to build 'file:///vllm-workspace/vllm-ascend' when installing build dependencies
```

### CI-05：run 51631072726 / attempt 1（#388，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/1

- pip 失败 job：310p-openeuler arm64（job 159590387061）；a5-ubuntu arm64（job 159590387241）

#### 310p-openeuler arm64（job 159590387061，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/job/159590387061)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T17:18:09.0040622Z #14 228.3 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T17:18:09.1566267Z #14 228.3    - 0 bytes ? 0:00:00
2026-12-24T17:18:09.2334468Z #14 228.5 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T17:18:09.2335587Z #14 228.5     unknown package:
2026-12-24T17:18:09.2336086Z #14 228.5         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T17:18:09.2336770Z #14 228.5              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### a5-ubuntu arm64（job 159590387241，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/job/159590387241)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T17:28:19.5916875Z #14 221.5 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T17:28:19.7451670Z #14 221.5    - 0 bytes ? 0:00:00
2026-12-24T17:28:19.9034165Z #14 221.8 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T17:28:19.9035273Z #14 221.8     unknown package:
2026-12-24T17:28:19.9035866Z #14 221.8         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T17:28:19.9036555Z #14 221.8              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

### CI-06：run 51631072726 / attempt 2（#388，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/2

- pip 失败 job：a5-ubuntu arm64（job 159623176363）

#### a5-ubuntu arm64（job 159623176363，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/job/159623176363)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-24T18:16:26.3748218Z #14 206.5 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T18:16:26.5271145Z #14 206.5    - 0 bytes ? 0:00:00
2026-12-24T18:16:26.5849953Z #14 206.7 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T18:16:26.5851551Z #14 206.7     unknown package:
2026-12-24T18:16:26.5852093Z #14 206.7         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T18:16:26.5852797Z #14 206.7              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

### CI-07：run 51631072726 / attempt 3（#388，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/3

- pip 失败 job：a5-ubuntu arm64（job 159645594340）

#### a5-ubuntu arm64（job 159645594340，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/job/159645594340)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-24T18:58:20.4292622Z #14 198.4 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T18:58:20.5813185Z #14 198.4    - 0 bytes ? 0:00:00
2026-12-24T18:58:20.6283180Z #14 198.6 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T18:58:20.6284266Z #14 198.6     unknown package:
2026-12-24T18:58:20.6284763Z #14 198.6         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T18:58:20.6285461Z #14 198.6              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

### CI-08：run 51631072726 / attempt 4（#388，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/attempts/4

- pip 失败 job：a5-ubuntu arm64（job 159652587090）

#### a5-ubuntu arm64（job 159652587090，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51631072726/job/159652587090)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-24T19:12:10.0145895Z #14 191.0 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T19:12:10.1669409Z #14 191.0    - 0 bytes ? 0:00:00
2026-12-24T19:12:10.2221500Z #14 191.3 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T19:12:10.2222727Z #14 191.3     unknown package:
2026-12-24T19:12:10.2223279Z #14 191.3         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T19:12:10.2224078Z #14 191.3              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

### CI-09：run 51617951868 / attempt 1（#387，releases/v0.34.0）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/1

- pip 失败 job：310p-openeuler arm64（job 159546496715）；a5-openeuler arm64（job 159546496367）；a2-ubuntu arm64（job 159546496368）
- collect 下游失败 job：job 159574597682

#### 310p-openeuler arm64（job 159546496715，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/job/159546496715)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T16:03:29.6623527Z #14 200.7 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T16:03:29.8143242Z #14 200.7    - 0 bytes ? 0:00:00
2026-12-24T16:03:29.8693055Z #14 200.9 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T16:03:29.8694230Z #14 200.9     unknown package:
2026-12-24T16:03:29.8695250Z #14 200.9         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T16:03:29.8696215Z #14 200.9              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### a5-openeuler arm64（job 159546496367，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/job/159546496367)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-24T16:03:53.6701466Z #14 199.6 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T16:03:53.8225735Z #14 199.6    - 0 bytes ? 0:00:00
2026-12-24T16:03:53.8890995Z #14 199.8 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T16:03:53.8892118Z #14 199.8     unknown package:
2026-12-24T16:03:53.8892648Z #14 199.8         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T16:03:53.8893348Z #14 199.8              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### a2-ubuntu arm64（job 159546496368，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/job/159546496368)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-24T16:03:29.7926552Z #14 196.9 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T16:03:29.9446388Z #14 196.9    - 0 bytes ? 0:00:00
2026-12-24T16:03:30.0075814Z #14 197.2 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T16:03:30.0077012Z #14 197.2     unknown package:
2026-12-24T16:03:30.0077500Z #14 197.2         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T16:03:30.0078181Z #14 197.2              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### collect-build-info（job 159574597682）— 下游失败

```text
2026-12-24T16:38:59.7533156Z ValueError: Missing published image reports: [('base', '310p', 'openeuler'), ('base', 'a2', 'ubuntu'), ('base', 'a5', 'openeuler'), ('nightly', '310p', 'openeuler'), ('nightly', 'a2', 'ubuntu'), ('nightly', 'a5', 'openeuler')]
```

### CI-10：run 51617951868 / attempt 2（#387，releases/v0.34.0）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/2

- pip 失败 job：a2-ubuntu arm64（job 159583111740）
- collect 下游失败 job：job 159608469448

#### a2-ubuntu arm64（job 159583111740，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/job/159583111740)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T17:07:42.2709085Z #14 193.3 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T17:07:42.4234217Z #14 193.3    - 0 bytes ? 0:00:00
2026-12-24T17:07:42.4767803Z #14 193.5 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T17:07:42.4769006Z #14 193.5     unknown package:
2026-12-24T17:07:42.4769515Z #14 193.5         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T17:07:42.4770233Z #14 193.5              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### collect-build-info（job 159608469448）— 下游失败

```text
2026-12-24T17:42:26.0485709Z ValueError: Missing published image reports: [('base', 'a2', 'ubuntu'), ('nightly', 'a2', 'ubuntu')]
```

### CI-11：run 51617951868 / attempt 3（#387，releases/v0.34.0）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/3

- pip 失败 job：a2-ubuntu arm64（job 159622887257）
- collect 下游失败 job：job 159636933963

#### a2-ubuntu arm64（job 159622887257，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/job/159622887257)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T18:14:12.3266257Z #14 212.4 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T18:14:12.4790965Z #14 212.4    - 0 bytes ? 0:00:00
2026-12-24T18:14:12.5384940Z #14 212.6 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T18:14:12.5386025Z #14 212.6     unknown package:
2026-12-24T18:14:12.5386537Z #14 212.6         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T18:14:12.5387242Z #14 212.6              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### collect-build-info（job 159636933963）— 下游失败

```text
2026-12-24T18:36:45.5112531Z ValueError: Missing published image reports: [('base', 'a2', 'ubuntu'), ('nightly', 'a2', 'ubuntu')]
```

### CI-12：run 51617951868 / attempt 4（#387，releases/v0.34.0）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/attempts/4

- pip 失败 job：a2-ubuntu arm64（job 159645578746）
- collect 下游失败 job：job 159650057142

#### a2-ubuntu arm64（job 159645578746，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51617951868/job/159645578746)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-24T18:58:20.4183810Z #14 198.4 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T18:58:20.5708313Z #14 198.4    - 0 bytes ? 0:00:00
2026-12-24T18:58:20.6164346Z #14 198.6 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T18:58:20.6165431Z #14 198.6     unknown package:
2026-12-24T18:58:20.6165933Z #14 198.6         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T18:58:20.6166638Z #14 198.6              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### collect-build-info（job 159650057142）— 下游失败

```text
2026-12-24T19:02:58.8594242Z ValueError: Missing published image reports: [('base', 'a2', 'ubuntu'), ('nightly', 'a2', 'ubuntu')]
```

### CI-13：run 51590213010 / attempt 1（#385，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/attempts/1

- pip 失败 job：310p-openeuler arm64（job 159453656762）；a3-ubuntu arm64（job 159453656564）
- collect 下游失败 job：job 159477680399

#### 310p-openeuler arm64（job 159453656762，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/job/159453656762)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

> 该 job 日志中出现 2 次相同错误，以下为第一处。

```text
2026-12-24T13:09:18.0276514Z #14 230.3 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T13:09:18.1801476Z #14 230.3    - 0 bytes ? 0:00:00
2026-12-24T13:09:18.2420738Z #14 230.5 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T13:09:18.2421881Z #14 230.5     unknown package:
2026-12-24T13:09:18.2422406Z #14 230.5         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T13:09:18.2423146Z #14 230.5              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### a3-ubuntu arm64（job 159453656564，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/job/159453656564)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T13:07:15.6433240Z #15 248.8 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T13:07:15.7957879Z #15 248.8    - 0 bytes ? 0:00:00
2026-12-24T13:07:15.8584843Z #15 249.0 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T13:07:15.8585969Z #15 249.0     unknown package:
2026-12-24T13:07:15.8586486Z #15 249.0         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T13:07:15.8587208Z #15 249.0              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### collect-build-info（job 159477680399）— 下游失败

```text
2026-12-24T13:45:21.9039234Z ValueError: Missing published image reports: [('base', '310p', 'openeuler'), ('base', 'a3', 'ubuntu'), ('nightly', '310p', 'openeuler'), ('nightly', 'a3', 'ubuntu')]
```

### CI-14：run 51590213010 / attempt 2（#385，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/attempts/2

- pip 失败 job：310p-openeuler arm64（job 159481891937）
- collect 下游失败 job：job 159501755645

#### 310p-openeuler arm64（job 159481891937，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/job/159481891937)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T14:00:34.0677838Z #14 204.1 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T14:00:34.2188482Z #14 204.1    - 0 bytes ? 0:00:00
2026-12-24T14:00:34.2918724Z #14 204.4 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T14:00:34.2919868Z #14 204.4     unknown package:
2026-12-24T14:00:34.2920370Z #14 204.4         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T14:00:34.2921082Z #14 204.4              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### collect-build-info（job 159501755645）— 下游失败

```text
2026-12-24T14:28:42.3862065Z ValueError: Missing published image reports: [('base', '310p', 'openeuler'), ('nightly', '310p', 'openeuler')]
```

### CI-15：run 51590213010 / attempt 3（#385，main）— pip

链接：https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/attempts/3

- pip 失败 job：310p-openeuler arm64（job 159515073343）
- collect 下游失败 job：job 159530539407

#### 310p-openeuler arm64（job 159515073343，[日志](https://github.com/vllm-project/vllm-ascend/actions/runs/51590213010/job/159515073343)）— pip / triton 3.6.0 aarch64 wheel 下载 0 字节

```text
2026-12-24T14:57:12.7699169Z #14 214.8 Downloading triton-3.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl
2026-12-24T14:57:12.9234096Z #14 214.9    - 0 bytes ? 0:00:00
2026-12-24T14:57:13.0613015Z #14 215.1 ERROR: THESE PACKAGES DO NOT MATCH THE HASHES FROM THE REQUIREMENTS FILE. If you have updated the package versions, please update the hashes. Otherwise, examine the package contents carefully; someone may have tampered with them.
2026-12-24T14:57:13.0614569Z #14 215.1     unknown package:
2026-12-24T14:57:13.0615074Z #14 215.1         Expected sha256 6e42d084864d12b8784736fe51a0cd05f6cc56775b25c8102c9d80c421f4e298
2026-12-24T14:57:13.0615774Z #14 215.1              Got        e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

#### collect-build-info（job 159530539407）— 下游失败

```text
2026-12-24T15:19:39.2716340Z ValueError: Missing published image reports: [('base', '310p', 'openeuler'), ('nightly', '310p', 'openeuler')]
```

---

## 3. 公共错误特征（便于检索）

| 类别 | 关键错误行 |
|---|---|
| yum repomd 校验不匹配 | `Downloading successful, but checksum doesn't match`；`Cannot download repomd.xml: Cannot download repodata/repomd.xml: All mirrors were tried` |
| yum 元数据/包下载失败 | `Status code: 404/503`、`Curl error (18): Transferred a partial file`、`Curl error (28): Timeout was reached`、`perl-libs...: No more mirrors to try` |
| pip triton 0 字节 | `Downloading triton-3.6.0...aarch64...whl` → `- 0 bytes ? 0:00:00`；`Expected sha256 6e42d084…` / `Got e3b0c442…`（空文件） |
| pip torch 哈希不匹配 | `Expected sha256 4ca4a939…` / `Got 2b448aba…`；`ERROR: Failed to build 'file:///vllm-workspace/vllm-ascend' when installing build dependencies` |

## 4. 备注

- 15 个 CI 中，除 #387（CI-09 ~ CI-12）最终 failure 外，其余 run（#385、#388、#392、#394、#395、#396）的失败 attempt 均在后续 attempt 成功恢复。
- #369（run 50848143247）已按要求排除：其根因是 collect job 下载 artifact 时 GitHub API `ETIMEDOUT`，导致 `build-info-image-1-nightly-a3-ubuntu` 未下载，与 yum/pip 无关。
- 本报告未修改任何构建仓库；日志中的时间均为 UTC。
