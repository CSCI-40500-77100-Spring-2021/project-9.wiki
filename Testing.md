[unit test 1](https://github.com/CSCI-40500-77100-Spring-2021/project-9/blob/master/tests/test_fptp.py)

[unit test 2](https://github.com/CSCI-40500-77100-Spring-2021/project-9/blob/master/tests/test_irv.py)

[badge](FIX ME)

## [Recent test run](https://github.com/CSCI-40500-77100-Spring-2021/project-9/runs/2652108890?check_suite_focus=true)

2021-05-24T00:50:08.0572854Z ##[section]Starting: Request a runner to run this job
2021-05-24T00:50:08.2128768Z Can't find any online and idle self-hosted runner in current repository that matches the required labels: 'ubuntu-latest'
2021-05-24T00:50:08.2128867Z Can't find any online and idle self-hosted runner in current repository's account/organization that matches the required labels: 'ubuntu-latest'
2021-05-24T00:50:08.2129321Z Found online and idle hosted runner in current repository's account/organization that matches the required labels: 'ubuntu-latest'
2021-05-24T00:50:08.4065357Z ##[section]Finishing: Request a runner to run this job
2021-05-24T00:50:17.6665599Z Current runner version: '2.278.0'
2021-05-24T00:50:17.6695078Z ##[group]Operating System
2021-05-24T00:50:17.6696157Z Ubuntu
2021-05-24T00:50:17.6696639Z 20.04.2
2021-05-24T00:50:17.6697185Z LTS
2021-05-24T00:50:17.6697776Z ##[endgroup]
2021-05-24T00:50:17.6698389Z ##[group]Virtual Environment
2021-05-24T00:50:17.6699234Z Environment: ubuntu-20.04
2021-05-24T00:50:17.6699889Z Version: 20210517.1
2021-05-24T00:50:17.6700988Z Included Software: https://github.com/actions/virtual-environments/blob/ubuntu20/20210517.1/images/linux/Ubuntu2004-README.md
2021-05-24T00:50:17.6702570Z Image Release: https://github.com/actions/virtual-environments/releases/tag/ubuntu20%2F20210517.1
2021-05-24T00:50:17.6703580Z ##[endgroup]
2021-05-24T00:50:17.6705801Z ##[group]GITHUB_TOKEN Permissions
2021-05-24T00:50:17.6707112Z Actions: write
2021-05-24T00:50:17.6707747Z Checks: write
2021-05-24T00:50:17.6708293Z Contents: write
2021-05-24T00:50:17.6708945Z Deployments: write
2021-05-24T00:50:17.6709657Z Issues: write
2021-05-24T00:50:17.6710287Z Metadata: read
2021-05-24T00:50:17.6710848Z Packages: write
2021-05-24T00:50:17.6711509Z PullRequests: write
2021-05-24T00:50:17.6712199Z RepositoryProjects: write
2021-05-24T00:50:17.6712952Z SecurityEvents: write
2021-05-24T00:50:17.6713557Z Statuses: write
2021-05-24T00:50:17.6714273Z ##[endgroup]
2021-05-24T00:50:17.6717462Z Prepare workflow directory
2021-05-24T00:50:17.7429812Z Prepare all required actions
2021-05-24T00:50:17.7443984Z Getting action download info
2021-05-24T00:50:18.0774310Z Download action repository 'actions/checkout@v2'
2021-05-24T00:50:19.7098774Z Download action repository 'actions/setup-python@v2'
2021-05-24T00:50:20.0650748Z ##[group]Run actions/checkout@v2
2021-05-24T00:50:20.0651504Z with:
2021-05-24T00:50:20.0652223Z   repository: CSCI-40500-77100-Spring-2021/project-9
2021-05-24T00:50:20.0653515Z   token: ***
2021-05-24T00:50:20.0654034Z   ssh-strict: true
2021-05-24T00:50:20.0654687Z   persist-credentials: true
2021-05-24T00:50:20.0655292Z   clean: true
2021-05-24T00:50:20.0655848Z   fetch-depth: 1
2021-05-24T00:50:20.0658582Z   lfs: false
2021-05-24T00:50:20.0659170Z   submodules: false
2021-05-24T00:50:20.0659719Z ##[endgroup]
2021-05-24T00:50:20.2970307Z Syncing repository: CSCI-40500-77100-Spring-2021/project-9
2021-05-24T00:50:20.2971449Z ##[group]Getting Git version info
2021-05-24T00:50:20.2972504Z Working directory is '/home/runner/work/project-9/project-9'
2021-05-24T00:50:20.3046612Z [command]/usr/bin/git version
2021-05-24T00:50:20.3229684Z git version 2.31.1
2021-05-24T00:50:20.3252616Z ##[endgroup]
2021-05-24T00:50:20.3259829Z Deleting the contents of '/home/runner/work/project-9/project-9'
2021-05-24T00:50:20.3264187Z ##[group]Initializing the repository
2021-05-24T00:50:20.3268942Z [command]/usr/bin/git init /home/runner/work/project-9/project-9
2021-05-24T00:50:20.3350608Z hint: Using 'master' as the name for the initial branch. This default branch name
2021-05-24T00:50:20.3351905Z hint: is subject to change. To configure the initial branch name to use in all
2021-05-24T00:50:20.3353095Z hint: of your new repositories, which will suppress this warning, call:
2021-05-24T00:50:20.3353945Z hint: 
2021-05-24T00:50:20.3354998Z hint: 	git config --global init.defaultBranch <name>
2021-05-24T00:50:20.3355837Z hint: 
2021-05-24T00:50:20.3356857Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2021-05-24T00:50:20.3358193Z hint: 'development'. The just-created branch can be renamed via this command:
2021-05-24T00:50:20.3359080Z hint: 
2021-05-24T00:50:20.3359917Z hint: 	git branch -m <name>
2021-05-24T00:50:20.3367955Z Initialized empty Git repository in /home/runner/work/project-9/project-9/.git/
2021-05-24T00:50:20.3380418Z [command]/usr/bin/git remote add origin https://github.com/CSCI-40500-77100-Spring-2021/project-9
2021-05-24T00:50:20.3439070Z ##[endgroup]
2021-05-24T00:50:20.3440092Z ##[group]Disabling automatic garbage collection
2021-05-24T00:50:20.3445094Z [command]/usr/bin/git config --local gc.auto 0
2021-05-24T00:50:20.3496102Z ##[endgroup]
2021-05-24T00:50:20.3499331Z ##[group]Setting up auth
2021-05-24T00:50:20.3506465Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2021-05-24T00:50:20.3551983Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :
2021-05-24T00:50:20.6769668Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2021-05-24T00:50:20.6772101Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :
2021-05-24T00:50:20.6774303Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2021-05-24T00:50:20.6775567Z ##[endgroup]
2021-05-24T00:50:20.6776334Z ##[group]Fetching the repository
2021-05-24T00:50:20.6778981Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --progress --no-recurse-submodules --depth=1 origin +0aaecca9a1198f962e77fe13865332a9f22a1206:refs/remotes/origin/master
2021-05-24T00:50:20.6780629Z remote: Enumerating objects: 32, done.        
2021-05-24T00:50:20.6781444Z remote: Counting objects:   3% (1/32)        
2021-05-24T00:50:20.6782207Z remote: Counting objects:   6% (2/32)        
2021-05-24T00:50:20.6782977Z remote: Counting objects:   9% (3/32)        
2021-05-24T00:50:20.6783751Z remote: Counting objects:  12% (4/32)        
2021-05-24T00:50:20.6784501Z remote: Counting objects:  15% (5/32)        
2021-05-24T00:50:20.6785476Z remote: Counting objects:  18% (6/32)        
2021-05-24T00:50:20.6786261Z remote: Counting objects:  21% (7/32)        
2021-05-24T00:50:20.6787026Z remote: Counting objects:  25% (8/32)        
2021-05-24T00:50:20.6787799Z remote: Counting objects:  28% (9/32)        
2021-05-24T00:50:20.6788551Z remote: Counting objects:  31% (10/32)        
2021-05-24T00:50:20.6789337Z remote: Counting objects:  34% (11/32)        
2021-05-24T00:50:20.6790100Z remote: Counting objects:  37% (12/32)        
2021-05-24T00:50:20.6790850Z remote: Counting objects:  40% (13/32)        
2021-05-24T00:50:20.6791619Z remote: Counting objects:  43% (14/32)        
2021-05-24T00:50:20.6792371Z remote: Counting objects:  46% (15/32)        
2021-05-24T00:50:20.6793134Z remote: Counting objects:  50% (16/32)        
2021-05-24T00:50:20.6793899Z remote: Counting objects:  53% (17/32)        
2021-05-24T00:50:20.6794646Z remote: Counting objects:  56% (18/32)        
2021-05-24T00:50:20.6795420Z remote: Counting objects:  59% (19/32)        
2021-05-24T00:50:20.6796176Z remote: Counting objects:  62% (20/32)        
2021-05-24T00:50:20.6797060Z remote: Counting objects:  65% (21/32)        
2021-05-24T00:50:20.6797831Z remote: Counting objects:  68% (22/32)        
2021-05-24T00:50:20.6798582Z remote: Counting objects:  71% (23/32)        
2021-05-24T00:50:20.6799343Z remote: Counting objects:  75% (24/32)        
2021-05-24T00:50:20.6800281Z remote: Counting objects:  78% (25/32)        
2021-05-24T00:50:20.6801325Z remote: Counting objects:  81% (26/32)        
2021-05-24T00:50:20.6802136Z remote: Counting objects:  84% (27/32)        
2021-05-24T00:50:20.6802881Z remote: Counting objects:  87% (28/32)        
2021-05-24T00:50:20.6803640Z remote: Counting objects:  90% (29/32)        
2021-05-24T00:50:20.6805908Z remote: Counting objects:  93% (30/32)        
2021-05-24T00:50:20.6806674Z remote: Counting objects:  96% (31/32)        
2021-05-24T00:50:20.6807450Z remote: Counting objects: 100% (32/32)        
2021-05-24T00:50:20.6808241Z remote: Counting objects: 100% (32/32), done.        
2021-05-24T00:50:20.6809067Z remote: Compressing objects:   3% (1/26)        
2021-05-24T00:50:20.6809888Z remote: Compressing objects:   7% (2/26)        
2021-05-24T00:50:20.6810690Z remote: Compressing objects:  11% (3/26)        
2021-05-24T00:50:20.6811510Z remote: Compressing objects:  15% (4/26)        
2021-05-24T00:50:20.6812493Z remote: Compressing objects:  19% (5/26)        
2021-05-24T00:50:20.6813311Z remote: Compressing objects:  23% (6/26)        
2021-05-24T00:50:20.6814118Z remote: Compressing objects:  26% (7/26)        
2021-05-24T00:50:20.6814917Z remote: Compressing objects:  30% (8/26)        
2021-05-24T00:50:20.6815739Z remote: Compressing objects:  34% (9/26)        
2021-05-24T00:50:20.6816540Z remote: Compressing objects:  38% (10/26)        
2021-05-24T00:50:20.6817365Z remote: Compressing objects:  42% (11/26)        
2021-05-24T00:50:20.6818185Z remote: Compressing objects:  46% (12/26)        
2021-05-24T00:50:20.6819002Z remote: Compressing objects:  50% (13/26)        
2021-05-24T00:50:20.6819832Z remote: Compressing objects:  53% (14/26)        
2021-05-24T00:50:20.6820653Z remote: Compressing objects:  57% (15/26)        
2021-05-24T00:50:20.6821462Z remote: Compressing objects:  61% (16/26)        
2021-05-24T00:50:20.6822286Z remote: Compressing objects:  65% (17/26)        
2021-05-24T00:50:20.6823097Z remote: Compressing objects:  69% (18/26)        
2021-05-24T00:50:20.6823906Z remote: Compressing objects:  73% (19/26)        
2021-05-24T00:50:20.6824729Z remote: Compressing objects:  76% (20/26)        
2021-05-24T00:50:20.6825528Z remote: Compressing objects:  80% (21/26)        
2021-05-24T00:50:20.6826339Z remote: Compressing objects:  84% (22/26)        
2021-05-24T00:50:20.6827135Z remote: Compressing objects:  88% (23/26)        
2021-05-24T00:50:20.6827950Z remote: Compressing objects:  92% (24/26)        
2021-05-24T00:50:20.6828763Z remote: Compressing objects:  96% (25/26)        
2021-05-24T00:50:20.6829665Z remote: Compressing objects: 100% (26/26)        
2021-05-24T00:50:20.6830534Z remote: Compressing objects: 100% (26/26), done.        
2021-05-24T00:50:20.6831912Z remote: Total 32 (delta 2), reused 22 (delta 0), pack-reused 0        
2021-05-24T00:50:20.6833236Z From https://github.com/CSCI-40500-77100-Spring-2021/project-9
2021-05-24T00:50:20.6835686Z  * [new ref]         0aaecca9a1198f962e77fe13865332a9f22a1206 -> origin/master
2021-05-24T00:50:20.6836882Z ##[endgroup]
2021-05-24T00:50:20.6837643Z ##[group]Determining the checkout info
2021-05-24T00:50:20.6838396Z ##[endgroup]
2021-05-24T00:50:20.6839093Z ##[group]Checking out the ref
2021-05-24T00:50:20.6840326Z [command]/usr/bin/git checkout --progress --force -B master refs/remotes/origin/master
2021-05-24T00:50:20.6841426Z Reset branch 'master'
2021-05-24T00:50:20.6842466Z Branch 'master' set up to track remote branch 'master' from 'origin'.
2021-05-24T00:50:20.6843297Z ##[endgroup]
2021-05-24T00:50:20.6873515Z [command]/usr/bin/git log -1 --format='%H'
2021-05-24T00:50:20.6874857Z '0aaecca9a1198f962e77fe13865332a9f22a1206'
2021-05-24T00:50:20.7002613Z ##[group]Run actions/setup-python@v2
2021-05-24T00:50:20.7003224Z with:
2021-05-24T00:50:20.7004024Z   python-version: 3.9
2021-05-24T00:50:20.7005092Z   token: ***
2021-05-24T00:50:20.7005594Z ##[endgroup]
2021-05-24T00:50:20.7744793Z Successfully setup CPython (3.9.5)
2021-05-24T00:50:20.7807634Z ##[group]Run python -m pip install --upgrade pip
2021-05-24T00:50:20.7808458Z [36;1mpython -m pip install --upgrade pip[0m
2021-05-24T00:50:20.7809138Z [36;1mpip install flake8 pytest[0m
2021-05-24T00:50:20.7809970Z [36;1mif [ -f requirements.txt ]; then pip install -r requirements.txt; fi[0m
2021-05-24T00:50:20.7863535Z shell: /usr/bin/bash -e {0}
2021-05-24T00:50:20.7864081Z env:
2021-05-24T00:50:20.7864763Z   pythonLocation: /opt/hostedtoolcache/Python/3.9.5/x64
2021-05-24T00:50:20.7865660Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.9.5/x64/lib
2021-05-24T00:50:20.7866332Z ##[endgroup]
2021-05-24T00:50:23.0445372Z Requirement already satisfied: pip in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (21.1.1)
2021-05-24T00:50:23.2238304Z Collecting pip
2021-05-24T00:50:23.2661322Z   Downloading pip-21.1.2-py3-none-any.whl (1.5 MB)
2021-05-24T00:50:23.4451577Z Installing collected packages: pip
2021-05-24T00:50:23.4454382Z   Attempting uninstall: pip
2021-05-24T00:50:23.4457695Z     Found existing installation: pip 21.1.1
2021-05-24T00:50:23.6299491Z     Uninstalling pip-21.1.1:
2021-05-24T00:50:23.6388256Z       Successfully uninstalled pip-21.1.1
2021-05-24T00:50:24.7028040Z Successfully installed pip-21.1.2
2021-05-24T00:50:25.3934887Z Collecting flake8
2021-05-24T00:50:25.4302430Z   Downloading flake8-3.9.2-py2.py3-none-any.whl (73 kB)
2021-05-24T00:50:25.5804916Z Collecting pytest
2021-05-24T00:50:25.5911180Z   Downloading pytest-6.2.4-py3-none-any.whl (280 kB)
2021-05-24T00:50:25.6767502Z Collecting pyflakes<2.4.0,>=2.3.0
2021-05-24T00:50:25.6836090Z   Downloading pyflakes-2.3.1-py2.py3-none-any.whl (68 kB)
2021-05-24T00:50:25.7156788Z Collecting mccabe<0.7.0,>=0.6.0
2021-05-24T00:50:25.7246399Z   Downloading mccabe-0.6.1-py2.py3-none-any.whl (8.6 kB)
2021-05-24T00:50:25.7578127Z Collecting pycodestyle<2.8.0,>=2.7.0
2021-05-24T00:50:25.7681383Z   Downloading pycodestyle-2.7.0-py2.py3-none-any.whl (41 kB)
2021-05-24T00:50:25.8180752Z Collecting iniconfig
2021-05-24T00:50:25.8265797Z   Downloading iniconfig-1.1.1-py2.py3-none-any.whl (5.0 kB)
2021-05-24T00:50:25.8855784Z Collecting packaging
2021-05-24T00:50:25.8944461Z   Downloading packaging-20.9-py2.py3-none-any.whl (40 kB)
2021-05-24T00:50:25.9371727Z Collecting attrs>=19.2.0
2021-05-24T00:50:25.9458669Z   Downloading attrs-21.2.0-py2.py3-none-any.whl (53 kB)
2021-05-24T00:50:26.0004824Z Collecting py>=1.8.2
2021-05-24T00:50:26.0095709Z   Downloading py-1.10.0-py2.py3-none-any.whl (97 kB)
2021-05-24T00:50:26.0439814Z Collecting toml
2021-05-24T00:50:26.0526182Z   Downloading toml-0.10.2-py2.py3-none-any.whl (16 kB)
2021-05-24T00:50:26.1005995Z Collecting pluggy<1.0.0a1,>=0.12
2021-05-24T00:50:26.1092744Z   Downloading pluggy-0.13.1-py2.py3-none-any.whl (18 kB)
2021-05-24T00:50:26.2571466Z Collecting pyparsing>=2.0.2
2021-05-24T00:50:26.2660853Z   Downloading pyparsing-2.4.7-py2.py3-none-any.whl (67 kB)
2021-05-24T00:50:26.3980812Z Installing collected packages: pyparsing, toml, pyflakes, pycodestyle, py, pluggy, packaging, mccabe, iniconfig, attrs, pytest, flake8
2021-05-24T00:50:27.1008166Z Successfully installed attrs-21.2.0 flake8-3.9.2 iniconfig-1.1.1 mccabe-0.6.1 packaging-20.9 pluggy-0.13.1 py-1.10.0 pycodestyle-2.7.0 pyflakes-2.3.1 pyparsing-2.4.7 pytest-6.2.4 toml-0.10.2
2021-05-24T00:50:27.7846448Z Collecting pytest==6.2.2
2021-05-24T00:50:27.8217449Z   Downloading pytest-6.2.2-py3-none-any.whl (280 kB)
2021-05-24T00:50:27.9450398Z Collecting requests==2.25.1
2021-05-24T00:50:27.9540573Z   Downloading requests-2.25.1-py2.py3-none-any.whl (61 kB)
2021-05-24T00:50:27.9756646Z Requirement already satisfied: py>=1.8.2 in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (from pytest==6.2.2->-r requirements.txt (line 1)) (1.10.0)
2021-05-24T00:50:27.9786455Z Requirement already satisfied: pluggy<1.0.0a1,>=0.12 in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (from pytest==6.2.2->-r requirements.txt (line 1)) (0.13.1)
2021-05-24T00:50:27.9804131Z Requirement already satisfied: toml in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (from pytest==6.2.2->-r requirements.txt (line 1)) (0.10.2)
2021-05-24T00:50:27.9823699Z Requirement already satisfied: packaging in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (from pytest==6.2.2->-r requirements.txt (line 1)) (20.9)
2021-05-24T00:50:27.9835540Z Requirement already satisfied: iniconfig in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (from pytest==6.2.2->-r requirements.txt (line 1)) (1.1.1)
2021-05-24T00:50:27.9849574Z Requirement already satisfied: attrs>=19.2.0 in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (from pytest==6.2.2->-r requirements.txt (line 1)) (21.2.0)
2021-05-24T00:50:28.0718150Z Collecting urllib3<1.27,>=1.21.1
2021-05-24T00:50:28.0808491Z   Downloading urllib3-1.26.4-py2.py3-none-any.whl (153 kB)
2021-05-24T00:50:28.1271374Z Collecting idna<3,>=2.5
2021-05-24T00:50:28.1360574Z   Downloading idna-2.10-py2.py3-none-any.whl (58 kB)
2021-05-24T00:50:28.1687565Z Collecting chardet<5,>=3.0.2
2021-05-24T00:50:28.1776689Z   Downloading chardet-4.0.0-py2.py3-none-any.whl (178 kB)
2021-05-24T00:50:28.2370186Z Collecting certifi>=2017.4.17
2021-05-24T00:50:28.2460061Z   Downloading certifi-2020.12.5-py2.py3-none-any.whl (147 kB)
2021-05-24T00:50:28.3272252Z Requirement already satisfied: pyparsing>=2.0.2 in /opt/hostedtoolcache/Python/3.9.5/x64/lib/python3.9/site-packages (from packaging->pytest==6.2.2->-r requirements.txt (line 1)) (2.4.7)
2021-05-24T00:50:28.4208071Z Installing collected packages: urllib3, idna, chardet, certifi, requests, pytest
2021-05-24T00:50:28.9910389Z   Attempting uninstall: pytest
2021-05-24T00:50:28.9914331Z     Found existing installation: pytest 6.2.4
2021-05-24T00:50:29.0178217Z     Uninstalling pytest-6.2.4:
2021-05-24T00:50:29.0201921Z       Successfully uninstalled pytest-6.2.4
2021-05-24T00:50:29.2410711Z Successfully installed certifi-2020.12.5 chardet-4.0.0 idna-2.10 pytest-6.2.2 requests-2.25.1 urllib3-1.26.4
2021-05-24T00:50:29.3078075Z ##[group]Run pytest
2021-05-24T00:50:29.3078608Z [36;1mpytest[0m
2021-05-24T00:50:29.3127528Z shell: /usr/bin/bash -e {0}
2021-05-24T00:50:29.3127970Z env:
2021-05-24T00:50:29.3128582Z   pythonLocation: /opt/hostedtoolcache/Python/3.9.5/x64
2021-05-24T00:50:29.3129392Z   LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.9.5/x64/lib
2021-05-24T00:50:29.3130001Z ##[endgroup]
2021-05-24T00:50:29.7277063Z ============================= test session starts ==============================
2021-05-24T00:50:29.7278766Z platform linux -- Python 3.9.5, pytest-6.2.2, py-1.10.0, pluggy-0.13.1
2021-05-24T00:50:29.7279976Z rootdir: /home/runner/work/project-9/project-9
2021-05-24T00:50:29.7280698Z collected 3 items
2021-05-24T00:50:29.7281076Z 
2021-05-24T00:50:29.8536221Z tests/test_fptp.py ..                                                    [ 66%]
2021-05-24T00:50:29.8537631Z tests/test_irv.py .                                                      [100%]
2021-05-24T00:50:29.8538649Z 
2021-05-24T00:50:29.8539850Z ============================== 3 passed in 0.20s ===============================
2021-05-24T00:50:29.8651282Z Post job cleanup.
2021-05-24T00:50:30.0768799Z [command]/usr/bin/git version
2021-05-24T00:50:30.0769510Z git version 2.31.1
2021-05-24T00:50:30.0773774Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2021-05-24T00:50:30.0775632Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :
2021-05-24T00:50:30.0777513Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2021-05-24T00:50:30.0778746Z http.https://github.com/.extraheader
2021-05-24T00:50:30.0780195Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2021-05-24T00:50:30.0782659Z [command]/usr/bin/git submodule foreach --recursive git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :
2021-05-24T00:50:30.0807508Z Cleaning up orphan processes