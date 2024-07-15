You may have to recompile SPM if there are any changes to it, or any file in `lameg/matlab`. Make sure you are using the DANC lab fork of [spm_dev](https://github.com/danclab/spm).

1. Copy `spm_make_standalone.m` from `lameg/matlab` to `spm_dev/config`. Edit the file to include the correct paths to `lameg/matlab/convert_mne_to_spm.m` and `lameg/matlab/spm_my_defaults.m` in the call to mcc at the end. If you want to add any other functions that should be available from python, add them here.

2. Make sure there are no `startup.m` files in your path or in `~/matlab`

3. Compile using Matlab R2019a. Run:
```
spm('defaults','eeg');
spm_make_standalone('/home/bonaiuto/laMEG/spm');
```

4. In `/home/bonaiuto/laMEG/spm/spm_standalone` run
```
bysp s spm_standalone.ctf 16
```

5. Delete `spm_standalone.ctf`