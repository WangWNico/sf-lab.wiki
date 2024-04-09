After receiving the attack file from the Red Team, the Blue Team put the the trace in AI4SEC2021.pynb Notebook to analyze.

![image](https://github.com/WangWNico/sf-lab/assets/146199594/b3ae99eb-e7a8-4941-b6a4-3043511db52f)
Change `gn = Graphlet('data/attacks/express', ioc, ['policies/ttps.yaml'])` to `gn = Graphlet('data/attacks/express', def=['policies/ttps.yaml'])`

![image](https://github.com/WangWNico/sf-lab/assets/146199594/365b4251-ce3e-404e-adb6-56982300edf7)
Change `gm = Graphlet('data/attacks/express/mon.1531776742.sf', _ioc, ['policies/ttps.yaml'])` to `gm = Graphlet('data/attacks/express/mon.1531776742.sf', def=['policies/ttps.yaml'])`