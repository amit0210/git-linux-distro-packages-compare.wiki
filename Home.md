Welcome to the git-linux-distro-packages-compare wiki!


For Git , first get the git clone, pasted in a terminal (Perceval Venv) and run it and then download it source code ( Package) and follow the compare script : Check the below result with the exe script.

The package mostly in .XZ file extension to unzip the extension you need to run the following scripts : $ tar xf myarchive.tar.xz (my archive = package name)

amit@amit-XPS-13-9350:~$ git clone https://github.com/jgbarah/Perceval-demos.git
Cloning into 'Perceval-demos'...
remote: Counting objects: 66, done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 66 (delta 2), reused 0 (delta 0), pack-reused 60
Unpacking objects: 100% (66/66), done.
Checking connectivity... done.
amit@amit-XPS-13-9350:~$ cd Perceval-demos/
amit@amit-XPS-13-9350:~/Perceval-demos$ ls
analyze_baserock.py analyze_git.py diff_test.py
analyze_github.py dashboards.py README.md
amit@amit-XPS-13-9350:~/Perceval-demos$ git clone git://git.gnome.org/tomboy
Cloning into 'tomboy'...
remote: Counting objects: 26052, done.
remote: Compressing objects: 100% (7433/7433), done.
remote: Total 26052 (delta 18970), reused 25363 (delta 18409)
Receiving objects: 100% (26052/26052), 16.92 MiB | 926.00 KiB/s, done.
Resolving deltas: 100% (18970/18970), done.
Checking connectivity... done.
amit@amit-XPS-13-9350:~/Perceval-demos$ mv /Downloads/tomboy-1.15.4.tar.xz .
amit@amit-XPS-13-9350:/Perceval-demos$ ls
analyze_baserock.py analyze_github.py analyze_git.py dashboards.py diff_test.py README.md tomboy tomboy-1.15.4.tar.xz
amit@amit-XPS-13-9350:~/Perceval-demos$ tar -xJf tomboy
tomboy/ tomboy-1.15.4.tar.xz
amit@amit-XPS-13-9350:~/Perceval-demos$ tar -xJf tomboy-1.15.4.tar.xz
amit@amit-XPS-13-9350:~/Perceval-demos$ ls
analyze_baserock.py analyze_git.py diff_test.py tomboy tomboy-1.15.4.tar.xz
analyze_github.py dashboards.py README.md tomboy-1.15.4
amit@amit-XPS-13-9350:~/Perceval-demos$ source venv/bin/activated
bash: venv/bin/activated: No such file or directory
amit@amit-XPS-13-9350:~/Perceval-demos$ source venv/bin/activate
bash: venv/bin/activate: No such file or directory
amit@amit-XPS-13-9350:~/Perceval-demos$ source /amitpython/venv/bin/activate
(venv)amit@amit-XPS-13-9350:/Perceval-demos$ diff_test.py --repo tomboy -p tomboy-1.15.4 --after 2013-02-01 --step 100 -l info
diff_test.py: command not found
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ echo $PATH
/home/amit/amitpython/venv/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:cvsanalydir
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ ./diff_test.py --repo tomboy -p tomboy-1.15.4 --after 2013-02-01 --step 100 -l info
Traceback (most recent call last):
File "./diff_test.py", line 37, in <module>
import perceval.backends
ImportError: No module named 'perceval'
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ python3
Python 3.4.3+ (default, Oct 14 2015, 16:03:50)
[GCC 5.2.1 20151010] on linux
Type "help", "copyright", "credits" or "license" for more information.

            import perceval

Traceback (most recent call last):
File "<stdin>", line 1, in <module>
ImportError: No module named 'perceval'

            exit

Use exit() or Ctrl-D (i.e. EOF) to exit

            exit()

(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ python3
Python 3.4.3+ (default, Oct 14 2015, 16:03:50)
[GCC 5.2.1 20151010] on linux
Type "help", "copyright", "credits" or "license" for more information.

            import perceval
            exit()

(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ ./diff_test.py --repo tomboy -p tomboy-1.15.4 --after 2013-02-01 --step 100 -l info
Traceback (most recent call last):
File "./diff_test.py", line 37, in <module>
import perceval.backends
File "/home/amit/amitpython/venv/lib/python3.4/site-packages/perceval/backends/__init__.py", line 23, in <module>
from .bugzilla import Bugzilla, BugzillaCommand
File "/home/amit/amitpython/venv/lib/python3.4/site-packages/perceval/backends/bugzilla.py", line 31, in <module>
import bs4
ImportError: No module named 'bs4'
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ ./diff_test.py --repo tomboy -p tomboy-1.15.4 --after 2013-02-01 --step 100 -l info
Traceback (most recent call last):
File "./diff_test.py", line 37, in <module>
import perceval.backends
File "/home/amit/amitpython/venv/lib/python3.4/site-packages/perceval/backends/__init__.py", line 23, in <module>
from .bugzilla import Bugzilla, BugzillaCommand
File "/home/amit/amitpython/venv/lib/python3.4/site-packages/perceval/backends/bugzilla.py", line 33, in <module>
import requests
ImportError: No module named 'requests'
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ pip install python3-requests
Downloading/unpacking python3-requests
Could not find any downloads that satisfy the requirement python3-requests
Cleaning up...
No distributions at all found for python3-requests
Storing debug log for failure in /home/amit/.pip/pip.log
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ pip install python-requests
Downloading/unpacking python-requests
Could not find any downloads that satisfy the requirement python-requests
Cleaning up...
No distributions at all found for python-requests
Storing debug log for failure in /home/amit/.pip/pip.log
^C
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ pip install requests
Downloading/unpacking requests
Downloading requests-2.9.1-py2.py3-none-any.whl (501kB): 501kB downloaded
Installing collected packages: requests
Successfully installed requests
Cleaning up...
(venv)amit@amit-XPS-13-9350:~/Perceval-demos$ ./diff_test.py --repo tomboy -p tomboy-1.15.4 --after 2013-02-01 --step 100 -l info
INFO:Fetching commits: 'tbd' git repository from 2013-02-01 00:00:00
INFO:Fetch process completed: 161 commits fetched
INFO:161 commits parsed.
INFO:Computing metrics for 0.
INFO:{'left_lines': 7606, 'removed_lines': 31042, 'diff_files': 94, 'right_files': 675, 'total_lines': 221699, 'date': 'Thu May 21 06:37:29 2015 +0000', 'total_files': 851, 'commit': 'c10e48608f9d4b71f2234b573c69c268212788c0', 'added_lines': 38038, 'right_lines': 145013, 'left_files': 82, 'commit_seq': 0}
INFO:Computing metrics for 100.
INFO:{'left_lines': 7809, 'removed_lines': 1, 'diff_files': 1, 'right_files': 683, 'total_lines': 150895, 'date': 'Tue Jan 14 23:01:36 2014 -0800', 'total_files': 762, 'commit': 'bf5d20730b5e932616ed810c7b00ab1fc2e03096', 'added_lines': 1, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 100}
INFO:Computing metrics for 160.
INFO:{'left_lines': 10486, 'removed_lines': 15487, 'diff_files': 40, 'right_files': 683, 'total_lines': 180597, 'date': 'Mon Mar 21 17:55:39 2016 +0000', 'total_files': 805, 'commit': '1df0bae7ceac471750c30d2666b93c4c95a9f194', 'added_lines': 11540, 'right_lines': 143084, 'left_files': 82, 'commit_seq': 160}
INFO:values: [221699]
INFO:indexes [0]
INFO:values: [221699, 150895]
INFO:indexes [0, 100]
INFO:values: [221699, 150895, 180597]
INFO:indexes [0, 100, 160]
INFO:values: [221699, 150895, 180597]
INFO:indexes [0, 100, 160]
INFO:Step: 100, left: 0, right: 160, min. seq: 100, min. value: 150895.
INFO:Computing metrics for 0.
INFO:Computing metrics for 50.
INFO:{'left_lines': 8031, 'removed_lines': 2254, 'diff_files': 32, 'right_files': 697, 'total_lines': 157280, 'date': 'Thu Apr 18 16:37:50 2013 +0200', 'total_files': 811, 'commit': 'bb4397977f86f1d5eb6de50890bf3a65faa6e3ca', 'added_lines': 3428, 'right_lines': 143567, 'left_files': 82, 'commit_seq': 50}
INFO:Computing metrics for 100.
INFO:Computing metrics for 150.
INFO:{'left_lines': 10486, 'removed_lines': 14265, 'diff_files': 39, 'right_files': 683, 'total_lines': 178712, 'date': 'Sat Jan 23 22:04:32 2016 +0100', 'total_files': 804, 'commit': '66a97906a6b023875bde7d3b2ee655a412ea9720', 'added_lines': 10877, 'right_lines': 143084, 'left_files': 82, 'commit_seq': 150}
INFO:Computing metrics for 160.
INFO:values: [221699]
INFO:indexes [0]
INFO:values: [221699, 157280]
INFO:indexes [0, 50]
INFO:values: [221699, 157280, 150895]
INFO:indexes [0, 50, 100]
INFO:values: [221699, 157280, 150895, 178712]
INFO:indexes [0, 50, 100, 150]
INFO:values: [157280, 150895, 178712, 180597]
INFO:indexes [50, 100, 150, 160]
INFO:values: [221699, 157280, 150895, 178712, 180597]
INFO:indexes [0, 50, 100, 150, 160]
INFO:Step: 50, left: 0, right: 160, min. seq: 100, min. value: 150895.
INFO:Computing metrics for 0.
INFO:Computing metrics for 25.
INFO:{'left_lines': 8030, 'removed_lines': 3241, 'diff_files': 40, 'right_files': 698, 'total_lines': 159230, 'date': 'Thu Apr 18 16:36:41 2013 +0200', 'total_files': 820, 'commit': 'c2a703a6c6465f001aa561e982c1b2f3afa0fb48', 'added_lines': 4337, 'right_lines': 143622, 'left_files': 82, 'commit_seq': 25}
INFO:Computing metrics for 50.
INFO:Computing metrics for 75.
INFO:{'left_lines': 7809, 'removed_lines': 1343, 'diff_files': 18, 'right_files': 683, 'total_lines': 154126, 'date': 'Wed Oct 9 21:13:06 2013 +0530', 'total_files': 779, 'commit': 'd06cbbf66664d64bca2a5d29c32bddd984a78ffc', 'added_lines': 1890, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 75}
INFO:Computing metrics for 100.
INFO:Computing metrics for 125.
INFO:{'left_lines': 7877, 'removed_lines': 8264, 'diff_files': 27, 'right_files': 683, 'total_lines': 165264, 'date': 'Fri Jan 23 12:25:26 2015 +0000', 'total_files': 790, 'commit': 'ef7ddfb3ac6d82466f3d5d7f0b9d4efc3ae4bc32', 'added_lines': 6039, 'right_lines': 143084, 'left_files': 80, 'commit_seq': 125}
INFO:Computing metrics for 150.
INFO:Computing metrics for 160.
INFO:values: [221699]
INFO:indexes [0]
INFO:values: [221699, 159230]
INFO:indexes [0, 25]
INFO:values: [221699, 159230, 157280]
INFO:indexes [0, 25, 50]
INFO:values: [221699, 159230, 157280, 154126]
INFO:indexes [0, 25, 50, 75]
INFO:values: [159230, 157280, 154126, 150895]
INFO:indexes [25, 50, 75, 100]
INFO:values: [159230, 157280, 154126, 150895]
INFO:indexes [25, 50, 75, 100]
INFO:values: [159230, 157280, 154126, 150895]
INFO:indexes [25, 50, 75, 100]
INFO:values: [159230, 157280, 154126, 150895]
INFO:indexes [25, 50, 75, 100]
INFO:values: [221699, 159230, 157280, 154126, 150895, 165264]
INFO:indexes [0, 25, 50, 75, 100, 125]
INFO:Step: 25, left: 0, right: 125, min. seq: 100, min. value: 150895.
INFO:Computing metrics for 0.
INFO:Computing metrics for 12.
INFO:{'left_lines': 8030, 'removed_lines': 4260, 'diff_files': 44, 'right_files': 698, 'total_lines': 161223, 'date': 'Sun Feb 10 00:18:42 2013 -0200', 'total_files': 824, 'commit': '1231b94f14015b91892fc5290a03b5ac588412b9', 'added_lines': 5311, 'right_lines': 143622, 'left_files': 82, 'commit_seq': 12}
INFO:Computing metrics for 24.
INFO:{'left_lines': 8030, 'removed_lines': 3400, 'diff_files': 40, 'right_files': 698, 'total_lines': 159571, 'date': 'Tue Apr 9 17:02:40 2013 +0300', 'total_files': 820, 'commit': '6ffc343f9e6b164d1ecf6dff4aedb7af34aa28f7', 'added_lines': 4519, 'right_lines': 143622, 'left_files': 82, 'commit_seq': 24}
INFO:Computing metrics for 36.
INFO:{'left_lines': 8030, 'removed_lines': 5218, 'diff_files': 44, 'right_files': 698, 'total_lines': 163002, 'date': 'Fri May 30 15:37:34 2014 +0300', 'total_files': 824, 'commit': '15918b39649c3543a0098d51a16ee0f04e1bfa54', 'added_lines': 6132, 'right_lines': 143622, 'left_files': 82, 'commit_seq': 36}
INFO:Computing metrics for 48.
INFO:{'left_lines': 8031, 'removed_lines': 2422, 'diff_files': 34, 'right_files': 697, 'total_lines': 157638, 'date': 'Mon Apr 15 23:38:04 2013 -0500', 'total_files': 813, 'commit': '49ae4a9f1644240f1437469ba9ba0715036c7e94', 'added_lines': 3618, 'right_lines': 143567, 'left_files': 82, 'commit_seq': 48}
INFO:Computing metrics for 60.
INFO:{'left_lines': 8034, 'removed_lines': 2245, 'diff_files': 27, 'right_files': 697, 'total_lines': 157246, 'date': 'Fri Jul 5 10:31:57 2013 -0500', 'total_files': 806, 'commit': 'b962005173d8a4aa3d6a6845312abd476ac32b82', 'added_lines': 3400, 'right_lines': 143567, 'left_files': 82, 'commit_seq': 60}
INFO:Computing metrics for 72.
INFO:{'left_lines': 7810, 'removed_lines': 1545, 'diff_files': 20, 'right_files': 684, 'total_lines': 154612, 'date': 'Wed Oct 9 15:53:22 2013 +0530', 'total_files': 782, 'commit': '65ce4fdb51193be8c3754c68f61e2edf86bab38f', 'added_lines': 2124, 'right_lines': 143133, 'left_files': 78, 'commit_seq': 72}
INFO:Computing metrics for 84.
INFO:{'left_lines': 7809, 'removed_lines': 585, 'diff_files': 13, 'right_files': 683, 'total_lines': 152158, 'date': 'Mon Nov 4 12:59:50 2013 -0600', 'total_files': 774, 'commit': '8f4cdb289c6154d278486c1c70f42d5163807ea9', 'added_lines': 680, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 84}
INFO:Computing metrics for 96.
INFO:{'left_lines': 7809, 'removed_lines': 156, 'diff_files': 2, 'right_files': 683, 'total_lines': 151236, 'date': 'Fri Jan 3 16:52:52 2014 +0100', 'total_files': 763, 'commit': '366a21f0d08954b4ea106b87f1d810e851df5fcd', 'added_lines': 187, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 96}
INFO:Computing metrics for 108.
INFO:{'left_lines': 7804, 'removed_lines': 1080, 'diff_files': 14, 'right_files': 683, 'total_lines': 152969, 'date': 'Tue Apr 15 14:33:29 2014 +0200', 'total_files': 775, 'commit': '9d63204677a023261f36a217056134b1b33c3b76', 'added_lines': 1001, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 108}
INFO:Computing metrics for 120.
INFO:{'left_lines': 7877, 'removed_lines': 7459, 'diff_files': 24, 'right_files': 683, 'total_lines': 163742, 'date': 'Wed Dec 3 12:31:44 2014 +0000', 'total_files': 787, 'commit': 'c2452479c18ea138ece7eb4368153465a306c4d4', 'added_lines': 5322, 'right_lines': 143084, 'left_files': 80, 'commit_seq': 120}
INFO:Computing metrics for 125.
INFO:values: [221699]
INFO:indexes [0]
INFO:values: [221699, 161223]
INFO:indexes [0, 12]
INFO:values: [221699, 161223, 159571]
INFO:indexes [0, 12, 24]
INFO:values: [221699, 161223, 159571, 159230]
INFO:indexes [0, 12, 24, 25]
INFO:values: [161223, 159571, 159230, 163002]
INFO:indexes [12, 24, 25, 36]
INFO:values: [161223, 159571, 159230, 157638]
INFO:indexes [12, 24, 25, 48]
INFO:values: [159571, 159230, 157638, 157280]
INFO:indexes [24, 25, 48, 50]
INFO:values: [159230, 157638, 157280, 157246]
INFO:indexes [25, 48, 50, 60]
INFO:values: [157638, 157280, 157246, 154612]
INFO:indexes [48, 50, 60, 72]
INFO:values: [157280, 157246, 154612, 154126]
INFO:indexes [50, 60, 72, 75]
INFO:values: [157246, 154612, 154126, 152158]
INFO:indexes [60, 72, 75, 84]
INFO:values: [154612, 154126, 152158, 151236]
INFO:indexes [72, 75, 84, 96]
INFO:values: [154126, 152158, 151236, 150895]
INFO:indexes [75, 84, 96, 100]
INFO:values: [152158, 151236, 150895, 152969]
INFO:indexes [84, 96, 100, 108]
INFO:values: [152158, 151236, 150895, 152969]
INFO:indexes [84, 96, 100, 108]
INFO:values: [152158, 151236, 150895, 152969]
INFO:indexes [84, 96, 100, 108]
INFO:values: [152158, 151236, 150895, 152969]
INFO:indexes [84, 96, 100, 108]
INFO:values: [152158, 151236, 150895, 152969]
INFO:indexes [84, 96, 100, 108]
INFO:values: [154126, 152158, 151236, 150895, 152969, 163742]
INFO:indexes [75, 84, 96, 100, 108, 120]
INFO:Step: 12, left: 75, right: 120, min. seq: 100, min. value: 150895.
INFO:Computing metrics for 75.
INFO:Computing metrics for 81.
INFO:{'left_lines': 7809, 'removed_lines': 631, 'diff_files': 15, 'right_files': 683, 'total_lines': 152271, 'date': 'Sun Oct 13 17:42:28 2013 +0200', 'total_files': 776, 'commit': '800b90bbf01a5924d159615363585eb434136e96', 'added_lines': 747, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 81}
INFO:Computing metrics for 87.
INFO:{'left_lines': 7809, 'removed_lines': 580, 'diff_files': 10, 'right_files': 683, 'total_lines': 152148, 'date': 'Fri Nov 22 11:24:08 2013 -0600', 'total_files': 771, 'commit': 'a3fa5c9e9e44eff1de31ff1fef9ae1efb0825c6d', 'added_lines': 675, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 87}
INFO:Computing metrics for 93.
INFO:{'left_lines': 7809, 'removed_lines': 325, 'diff_files': 5, 'right_files': 683, 'total_lines': 151596, 'date': 'Fri Dec 20 08:50:40 2013 -0800', 'total_files': 766, 'commit': 'ca3636ed14e05259a27d6e68d0d4a09e2686a2c8', 'added_lines': 378, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 93}
INFO:Computing metrics for 99.
INFO:{'left_lines': 7809, 'removed_lines': 0, 'diff_files': 0, 'right_files': 683, 'total_lines': 150893, 'date': 'Tue Jan 14 22:57:59 2014 -0800', 'total_files': 761, 'commit': '5353bfb4fc1d4d3063b0090c4e3d999c9db38647', 'added_lines': 0, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 99}
INFO:Computing metrics for 105.
INFO:{'left_lines': 7809, 'removed_lines': 1029, 'diff_files': 11, 'right_files': 683, 'total_lines': 152881, 'date': 'Sun Mar 2 23:30:31 2014 +0200', 'total_files': 772, 'commit': '3c8802a94f1f7211e7df12075434b6f41b31b050', 'added_lines': 959, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 105}
INFO:Computing metrics for 111.
INFO:{'left_lines': 7804, 'removed_lines': 2450, 'diff_files': 17, 'right_files': 683, 'total_lines': 155135, 'date': 'Thu Apr 24 16:57:37 2014 +0000', 'total_files': 778, 'commit': '38013fa1374da6ab56d70a8b0f2ed90aa03eafd6', 'added_lines': 1797, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 111}
INFO:Computing metrics for 117.
INFO:{'left_lines': 7859, 'removed_lines': 6079, 'diff_files': 21, 'right_files': 683, 'total_lines': 161270, 'date': 'Mon Nov 3 19:04:17 2014 +0200', 'total_files': 783, 'commit': '8f419d0690e44fb569a99e0acc047a681fe9d864', 'added_lines': 4248, 'right_lines': 143084, 'left_files': 79, 'commit_seq': 117}
INFO:Computing metrics for 120.
INFO:values: [221699]
INFO:indexes [0]
INFO:values: [221699, 161223]
INFO:indexes [0, 12]
INFO:values: [221699, 161223, 159571]
INFO:indexes [0, 12, 24]
INFO:values: [221699, 161223, 159571, 159230]
INFO:indexes [0, 12, 24, 25]
INFO:values: [161223, 159571, 159230, 163002]
INFO:indexes [12, 24, 25, 36]
INFO:values: [161223, 159571, 159230, 157638]
INFO:indexes [12, 24, 25, 48]
INFO:values: [159571, 159230, 157638, 157280]
INFO:indexes [24, 25, 48, 50]
INFO:values: [159230, 157638, 157280, 157246]
INFO:indexes [25, 48, 50, 60]
INFO:values: [157638, 157280, 157246, 154612]
INFO:indexes [48, 50, 60, 72]
INFO:values: [157280, 157246, 154612, 154126]
INFO:indexes [50, 60, 72, 75]
INFO:values: [157246, 154612, 154126, 152271]
INFO:indexes [60, 72, 75, 81]
INFO:values: [154612, 154126, 152271, 152158]
INFO:indexes [72, 75, 81, 84]
INFO:values: [154126, 152271, 152158, 152148]
INFO:indexes [75, 81, 84, 87]
INFO:values: [152271, 152158, 152148, 151596]
INFO:indexes [81, 84, 87, 93]
INFO:values: [152158, 152148, 151596, 151236]
INFO:indexes [84, 87, 93, 96]
INFO:values: [152148, 151596, 151236, 150893]
INFO:indexes [87, 93, 96, 99]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [152148, 151596, 151236, 150893, 150895, 152881]
INFO:indexes [87, 93, 96, 99, 100, 105]
INFO:Step: 6, left: 87, right: 105, min. seq: 99, min. value: 150893.
INFO:Computing metrics for 87.
INFO:Computing metrics for 90.
INFO:{'left_lines': 7809, 'removed_lines': 408, 'diff_files': 7, 'right_files': 683, 'total_lines': 151783, 'date': 'Fri Dec 6 11:37:10 2013 -0600', 'total_files': 768, 'commit': '65289e7b17be3e6011984c2ece7d646fa3a9cfca', 'added_lines': 482, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 90}
INFO:Computing metrics for 93.
INFO:Computing metrics for 96.
INFO:Computing metrics for 99.
INFO:Computing metrics for 102.
INFO:{'left_lines': 7809, 'removed_lines': 833, 'diff_files': 4, 'right_files': 683, 'total_lines': 152491, 'date': 'Tue Jan 28 18:47:46 2014 +0100', 'total_files': 765, 'commit': '30b9ef7fe19879b1232f2a2b337ddffe9eb84296', 'added_lines': 765, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 102}
INFO:Computing metrics for 105.
INFO:values: [221699]
INFO:indexes [0]
INFO:values: [221699, 161223]
INFO:indexes [0, 12]
INFO:values: [221699, 161223, 159571]
INFO:indexes [0, 12, 24]
INFO:values: [221699, 161223, 159571, 159230]
INFO:indexes [0, 12, 24, 25]
INFO:values: [161223, 159571, 159230, 163002]
INFO:indexes [12, 24, 25, 36]
INFO:values: [161223, 159571, 159230, 157638]
INFO:indexes [12, 24, 25, 48]
INFO:values: [159571, 159230, 157638, 157280]
INFO:indexes [24, 25, 48, 50]
INFO:values: [159230, 157638, 157280, 157246]
INFO:indexes [25, 48, 50, 60]
INFO:values: [157638, 157280, 157246, 154612]
INFO:indexes [48, 50, 60, 72]
INFO:values: [157280, 157246, 154612, 154126]
INFO:indexes [50, 60, 72, 75]
INFO:values: [157246, 154612, 154126, 152271]
INFO:indexes [60, 72, 75, 81]
INFO:values: [154612, 154126, 152271, 152158]
INFO:indexes [72, 75, 81, 84]
INFO:values: [154126, 152271, 152158, 152148]
INFO:indexes [75, 81, 84, 87]
INFO:values: [152271, 152158, 152148, 151783]
INFO:indexes [81, 84, 87, 90]
INFO:values: [152158, 152148, 151783, 151596]
INFO:indexes [84, 87, 90, 93]
INFO:values: [152148, 151783, 151596, 151236]
INFO:indexes [87, 90, 93, 96]
INFO:values: [151783, 151596, 151236, 150893]
INFO:indexes [90, 93, 96, 99]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151596, 151236, 150893, 150895]
INFO:indexes [93, 96, 99, 100]
INFO:values: [151783, 151596, 151236, 150893, 150895, 152491]
INFO:indexes [90, 93, 96, 99, 100, 102]
INFO:Step: 3, left: 90, right: 102, min. seq: 99, min. value: 150893.
INFO:Computing metrics for 90.
INFO:Computing metrics for 91.
INFO:{'left_lines': 7809, 'removed_lines': 326, 'diff_files': 6, 'right_files': 683, 'total_lines': 151607, 'date': 'Sat Dec 7 18:13:31 2013 +0100', 'total_files': 767, 'commit': '8ca377ea472be651d0db440cb8d0136b502f06e0', 'added_lines': 388, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 91}
INFO:Computing metrics for 92.
INFO:{'left_lines': 7809, 'removed_lines': 326, 'diff_files': 6, 'right_files': 683, 'total_lines': 151598, 'date': 'Fri Dec 20 08:47:47 2013 -0800', 'total_files': 767, 'commit': 'b968be498128504e22615875c65ea7c43f027356', 'added_lines': 379, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 92}
INFO:Computing metrics for 93.
INFO:Computing metrics for 94.
INFO:{'left_lines': 7809, 'removed_lines': 245, 'diff_files': 4, 'right_files': 683, 'total_lines': 151425, 'date': 'Sat Dec 21 22:49:36 2013 +0100', 'total_files': 765, 'commit': '6c768a6edf71961b28cacadcc8f148b5d0cd189b', 'added_lines': 287, 'right_lines': 143084, 'left_files': 78, 'commit_seq': 94}
INFO:Computing metrics for 95.
