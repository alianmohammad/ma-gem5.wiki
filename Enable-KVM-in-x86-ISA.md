follow: [https://gem5art.readthedocs.io/en/latest/tutorials/npb-tutorial.html](https://gem5art.readthedocs.io/en/latest/tutorials/npb-tutorial.html)

`cd gem5 git checkout d40f0bc579fb8b10da7181`  
`git remote add darchr https://github.com/darchr/gem5`  
`git fetch darchr`  
`git cherry-pick 6450aaa7ca9e3040fb9eecf69c51a01884ac370c`  
`git cherry-pick 3403665994b55f664f4edfc9074650aaa7ddcd2c`  
`scons build/X86/gem5.opt -j8`  

Then you need to make sure that your machine supports KVM.  

`kvm-ok`  
`$INFO: /dev/kvm exists KVM acceleration can be used`  

Then you should add your username to kvm group so you can run kvm without sudo access:

`sudo usermod -aG kvm`  

Then you should logout and then login  

Then if you ran gem5 and get this error:  

`panic: PerfKvmCounter::attach recieved error EACCESS This error may be caused by a too restrictive settin in the file '/proc/sys/kernel/perf_event_paranoid' The default value was changed to 2 in kernel 4.6 A value greater than 1 prevents gem5 from making the syscall to perf_event_open`  

You should simply do:  

`#echo "1" > /proc/sys/kernel/perf_event_paranoid`  

Note that if you are using dist-gem5 with KVM, then you should increase the sync interval to make sure that simulation proceeds. Otherwise the sync overhead is too high and does not let your simulation progress.  