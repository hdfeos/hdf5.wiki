# WATCHME Results — 2026-11-06

Results of the WATCHME.md workflow refresh on `hdfeos/hdf5` `develop` (HEAD `dcf0b75`). For each workflow, the latest **completed, non-cancelled** run is shown.

On 2026-11-07 ~00:17 UTC GitHub cancelled every in-progress run with "failure: repository invocation blocked", so the last few fixes are not yet verified.

## Summary

Total workflows: **72**

| Result | Count |
| --- | --- |
| PASS | 60 |
| FAIL (library) | 5 |
| FAIL (unverified/blocked) | 5 |
| NO RESULT | 2 |

- **PASS**: workflow succeeded; it was then disabled to save runner time (re-enable with `gh workflow enable`).
- **FAIL (library)**: workflow runs correctly but HDF5 tests fail; out of scope (workflow-only fixes).
- **FAIL (unverified/blocked)** / **NO RESULT**: a workflow fix is pushed but its run was cancelled by the block.

## Needs attention

| Workflow | Result | Run | Notes |
| --- | --- | --- | --- |
| [arm64.yml](https://github.com/hdfeos/hdf5/actions/workflows/arm64.yml) | FAIL | [42187680515](https://github.com/hdfeos/hdf5/actions/runs/42187680515) (`4bcfacb`) | OpenBSD arm64 8.0: 4 timeouts (testhdf5-select, dsets, cache_image, test_swmr) under emulation. Reruns on e3f5d7e/8a010c3/dcf0b75 were cancelled (repository invocation blocked). |
| [riscv64-lin.yml](https://github.com/hdfeos/hdf5/actions/workflows/riscv64-lin.yml) | FAIL | [42162237695](https://github.com/hdfeos/hdf5/actions/runs/42162237695) (`52033eb`) | run-on-arch exited 2. Reruns on e3f5d7e/8a010c3/dcf0b75 were cancelled (repository invocation blocked). |
| [win-ninja-icx-f-p-sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx-f-p-sf.yml) | NO RESULT | — | No completed run: e3f5d7e/8a010c3/dcf0b75 runs were cancelled (repository invocation blocked). |
| [mac-xcode.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-xcode.yml) | FAIL | [42307968123](https://github.com/hdfeos/hdf5/actions/runs/42307968123) (`8a010c3`) | filter_plugin and vol_plugin tests fail (library issue). |
| [mac-26_xcode_mpich_clang-20_d_s3_sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-26_xcode_mpich_clang-20_d_s3_sf.yml) | FAIL | [42312076153](https://github.com/hdfeos/hdf5/actions/runs/42312076153) (`dcf0b75`) | vol_plugin test fails (library issue). |
| [amd64_mac-15_ninja_cl-23_fl-23.yml](https://github.com/hdfeos/hdf5/actions/workflows/amd64_mac-15_ninja_cl-23_fl-23.yml) | NO RESULT | — | No completed run: cancelled by concurrency on new pushes, then by the repository invocation block. |
| [lin-gcc_min.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-gcc_min.yml) | FAIL | [42307968157](https://github.com/hdfeos/hdf5/actions/runs/42307968157) (`8a010c3`) | MinGW + Wine: dt_arith, swmr, err_compat fail (known MinGW failures). dcf0b75 run cancelled. |
| [nbsd-f-sh.yml](https://github.com/hdfeos/hdf5/actions/workflows/nbsd-f-sh.yml) | FAIL | [42307968127](https://github.com/hdfeos/hdf5/actions/runs/42307968127) (`8a010c3`) | NetBSD: ttsafe fails/times out (library issue). |
| [nbsd-f.yml](https://github.com/hdfeos/hdf5/actions/workflows/nbsd-f.yml) | FAIL | [42307968175](https://github.com/hdfeos/hdf5/actions/runs/42307968175) (`8a010c3`) | NetBSD: ttsafe fails/times out (library issue). |
| [lin-jl.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-jl.yml) | FAIL | [42307968244](https://github.com/hdfeos/hdf5/actions/runs/42307968244) (`8a010c3`) | HDF5.jl test suite fails (library/package issue, not a workflow issue). |
| [ompi.yml](https://github.com/hdfeos/hdf5/actions/workflows/ompi.yml) | FAIL | [42307968154](https://github.com/hdfeos/hdf5/actions/runs/42307968154) (`8a010c3`) | OpenBSD: MPI_TEST_t_bigio fails (MPI_ERR_COUNT; needs HDFGroup/hdf5#6863) plus 3 ph5diff segfaults. PMIx gds=hash fix in dcf0b75 not yet verified (run cancelled). |
| [win-ninja-icx-p.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx-p.yml) | FAIL | [42266693422](https://github.com/hdfeos/hdf5/actions/runs/42266693422) (`3a78cc7`) | Failed before the oneAPI 2026.2 install fix; reruns on e3f5d7e/8a010c3/dcf0b75 were cancelled (repository invocation blocked). |

## All workflows


### Arch

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| i386 | [i386-alp.yml](https://github.com/hdfeos/hdf5/actions/workflows/i386-alp.yml) | ✅ PASS | [42238283258](https://github.com/hdfeos/hdf5/actions/runs/42238283258) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| amd64 | [r.yml](https://github.com/hdfeos/hdf5/actions/workflows/r.yml) | ✅ PASS | [42217969118](https://github.com/hdfeos/hdf5/actions/runs/42217969118) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| arm64 | [arm64.yml](https://github.com/hdfeos/hdf5/actions/workflows/arm64.yml) | ❌ FAIL | [42187680515](https://github.com/hdfeos/hdf5/actions/runs/42187680515) | [`4bcfacb`](https://github.com/hdfeos/hdf5/commit/4bcfacb) | 2026-11-06 08:26:23 |
| armv7 | [armv7-lin.yml](https://github.com/hdfeos/hdf5/actions/workflows/armv7-lin.yml) | ✅ PASS | [42238283202](https://github.com/hdfeos/hdf5/actions/runs/42238283202) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| riscv64 | [riscv64-lin.yml](https://github.com/hdfeos/hdf5/actions/workflows/riscv64-lin.yml) | ❌ FAIL | [42162237695](https://github.com/hdfeos/hdf5/actions/runs/42162237695) | [`52033eb`](https://github.com/hdfeos/hdf5/commit/52033eb) | 2026-11-06 04:23:38 |
| powerpc64 | [ppc64le-lin.yml](https://github.com/hdfeos/hdf5/actions/workflows/ppc64le-lin.yml) | ✅ PASS | [42238283313](https://github.com/hdfeos/hdf5/actions/runs/42238283313) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| s390x | [s390x-lin.yml](https://github.com/hdfeos/hdf5/actions/workflows/s390x-lin.yml) | ✅ PASS | [42238283276](https://github.com/hdfeos/hdf5/actions/runs/42238283276) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |

### OS / BSD

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| FreeBSD | [fbsd.yml](https://github.com/hdfeos/hdf5/actions/workflows/fbsd.yml) | ✅ PASS | [42187679832](https://github.com/hdfeos/hdf5/actions/runs/42187679832) | [`4bcfacb`](https://github.com/hdfeos/hdf5/commit/4bcfacb) | 2026-11-06 08:26:23 |
| NetBSD | [nbsd.yml](https://github.com/hdfeos/hdf5/actions/workflows/nbsd.yml) | ✅ PASS | [42217969038](https://github.com/hdfeos/hdf5/actions/runs/42217969038) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| NetBSD | [arm64_nbsd.yml](https://github.com/hdfeos/hdf5/actions/workflows/arm64_nbsd.yml) | ✅ PASS | [42217969377](https://github.com/hdfeos/hdf5/actions/runs/42217969377) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| NetBSD | [nbsd-10.2.yml](https://github.com/hdfeos/hdf5/actions/workflows/nbsd-10.2.yml) | ✅ PASS | [42217969383](https://github.com/hdfeos/hdf5/actions/runs/42217969383) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |

### OS / Haiku

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Haiku | [haiku.yml](https://github.com/hdfeos/hdf5/actions/workflows/haiku.yml) | ✅ PASS | [42217969161](https://github.com/hdfeos/hdf5/actions/runs/42217969161) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |

### OS / Mac

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| mac26 | [mac26-off.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac26-off.yml) | ✅ PASS | [42217971817](https://github.com/hdfeos/hdf5/actions/runs/42217971817) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| mac15 | [mac15.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac15.yml) | ✅ PASS | [42266693428](https://github.com/hdfeos/hdf5/actions/runs/42266693428) | [`3a78cc7`](https://github.com/hdfeos/hdf5/commit/3a78cc7) | 2026-11-06 18:00:01 |
| mac15 | [mac15-xcode.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac15-xcode.yml) | ✅ PASS | [42238283447](https://github.com/hdfeos/hdf5/actions/runs/42238283447) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| mac15 | [mac15-ninja-h-j-ompi-cd.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac15-ninja-h-j-ompi-cd.yml) | ✅ PASS | [42217969201](https://github.com/hdfeos/hdf5/actions/runs/42217969201) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| iOS | [ios.yml](https://github.com/hdfeos/hdf5/actions/workflows/ios.yml) | ✅ PASS | [42217969092](https://github.com/hdfeos/hdf5/actions/runs/42217969092) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |

### OS / Linux

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Suse | [sus.yml](https://github.com/hdfeos/hdf5/actions/workflows/sus.yml) | ✅ PASS | [42217969275](https://github.com/hdfeos/hdf5/actions/runs/42217969275) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| Suse | [sus_t.yml](https://github.com/hdfeos/hdf5/actions/workflows/sus_t.yml) | ✅ PASS | [42217971623](https://github.com/hdfeos/hdf5/actions/runs/42217971623) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| Ubuntu | [arm64-lin.yml](https://github.com/hdfeos/hdf5/actions/workflows/arm64-lin.yml) | ✅ PASS | [42217969209](https://github.com/hdfeos/hdf5/actions/runs/42217969209) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |

### OS / Solaris

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Solaris | [sol.yml](https://github.com/hdfeos/hdf5/actions/workflows/sol.yml) | ✅ PASS | [42217969293](https://github.com/hdfeos/hdf5/actions/runs/42217969293) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |

### OS / Windows

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Windows | [win-ninja-icx.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx.yml) | ✅ PASS | [42238283616](https://github.com/hdfeos/hdf5/actions/runs/42238283616) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| Windows | [win-ninja-icx-f-p-sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx-f-p-sf.yml) | ⚠️ NO RESULT | — | — | — |
| MSYS2 | [msys2.yml](https://github.com/hdfeos/hdf5/actions/workflows/msys2.yml) | ✅ PASS | [42217969511](https://github.com/hdfeos/hdf5/actions/runs/42217969511) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| Cygwin | [cyg-ninja.yml](https://github.com/hdfeos/hdf5/actions/workflows/cyg-ninja.yml) | ✅ PASS | [42238283134](https://github.com/hdfeos/hdf5/actions/runs/42238283134) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |

### Build

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Ninja | [lin-ninja-nvhpc-f-p.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-ninja-nvhpc-f-p.yml) | ✅ PASS | [42271997076](https://github.com/hdfeos/hdf5/actions/runs/42271997076) | [`60942de`](https://github.com/hdfeos/hdf5/commit/60942de) | 2026-11-06 18:34:54 |
| Spack | [lin-spack-f-ompi.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-spack-f-ompi.yml) | ✅ PASS | [42238283118](https://github.com/hdfeos/hdf5/actions/runs/42238283118) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| Spack | [mac-spack-h5py.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-spack-h5py.yml) | ✅ PASS | [42217968995](https://github.com/hdfeos/hdf5/actions/runs/42217968995) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| Xcode | [mac-xcode.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-xcode.yml) | ❌ FAIL | [42307968123](https://github.com/hdfeos/hdf5/actions/runs/42307968123) | [`8a010c3`](https://github.com/hdfeos/hdf5/commit/8a010c3) | 2026-11-06 22:52:55 |
| Xcode | [mac15-xcode16.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac15-xcode16.yml) | ✅ PASS | [42187680009](https://github.com/hdfeos/hdf5/actions/runs/42187680009) | [`4bcfacb`](https://github.com/hdfeos/hdf5/commit/4bcfacb) | 2026-11-06 08:26:23 |

### Compilers

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| clang | [mac26-ninja-clang15-d-h-f-mpich-sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac26-ninja-clang15-d-h-f-mpich-sf.yml) | ✅ PASS | [42217969121](https://github.com/hdfeos/hdf5/actions/runs/42217969121) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| clang | [mac-26_mpich_clang-17_r_f_sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-26_mpich_clang-17_r_f_sf.yml) | ✅ PASS | [42217971737](https://github.com/hdfeos/hdf5/actions/runs/42217971737) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| clang | [mac-26_xcode_mpich_clang-20_d_s3_sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-26_xcode_mpich_clang-20_d_s3_sf.yml) | ❌ FAIL | [42312076153](https://github.com/hdfeos/hdf5/actions/runs/42312076153) | [`dcf0b75`](https://github.com/hdfeos/hdf5/commit/dcf0b75) | 2026-11-06 23:27:56 |
| clang | [mac-ninja-clang-j-ompi.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-ninja-clang-j-ompi.yml) | ✅ PASS | [42238283184](https://github.com/hdfeos/hdf5/actions/runs/42238283184) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| flang | [mac-15_ninja_cl-23_fl-23.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-15_ninja_cl-23_fl-23.yml) | ✅ PASS | [42286827084](https://github.com/hdfeos/hdf5/actions/runs/42286827084) | [`e3f5d7e`](https://github.com/hdfeos/hdf5/commit/e3f5d7e) | 2026-11-06 20:15:42 |
| flang | [amd64_mac-15_ninja_cl-23_fl-23.yml](https://github.com/hdfeos/hdf5/actions/workflows/amd64_mac-15_ninja_cl-23_fl-23.yml) | ⚠️ NO RESULT | — | — | — |
| flang | [mac15-ninja-clang19-fl-d-f-mpich-sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac15-ninja-clang19-fl-d-f-mpich-sf.yml) | ✅ PASS | [42217971628](https://github.com/hdfeos/hdf5/actions/runs/42217971628) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| gcc_arm | [lin-gcc_arm64.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-gcc_arm64.yml) | ✅ PASS | [42217969082](https://github.com/hdfeos/hdf5/actions/runs/42217969082) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| gcc_arm | [lin-gcc_arm64-cpp.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-gcc_arm64-cpp.yml) | ✅ PASS | [42217969313](https://github.com/hdfeos/hdf5/actions/runs/42217969313) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| gcc_min | [lin-gcc_min.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-gcc_min.yml) | ❌ FAIL | [42307968157](https://github.com/hdfeos/hdf5/actions/runs/42307968157) | [`8a010c3`](https://github.com/hdfeos/hdf5/commit/8a010c3) | 2026-11-06 22:52:55 |
| icx | [lin-icx.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-icx.yml) | ✅ PASS | [42238283322](https://github.com/hdfeos/hdf5/actions/runs/42238283322) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| icx | [lin-icx-f-p-sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-icx-f-p-sf.yml) | ✅ PASS | [42217971867](https://github.com/hdfeos/hdf5/actions/runs/42217971867) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| ifx | [win-ninja-icx-f.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx-f.yml) | ✅ PASS | [42238283089](https://github.com/hdfeos/hdf5/actions/runs/42238283089) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| ifx | [win-ninja-icx-f-sh.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx-f-sh.yml) | ✅ PASS | [42217969169](https://github.com/hdfeos/hdf5/actions/runs/42217969169) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| ifx | [win-ninja-icx-f-p.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx-f-p.yml) | ✅ PASS | [42238282738](https://github.com/hdfeos/hdf5/actions/runs/42238282738) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:36 |
| lfortran | [fbsd-lf-j.yml](https://github.com/hdfeos/hdf5/actions/workflows/fbsd-lf-j.yml) | ✅ PASS | [42217969342](https://github.com/hdfeos/hdf5/actions/runs/42217969342) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| ndk | [lin-ndk.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-ndk.yml) | ✅ PASS | [42217969285](https://github.com/hdfeos/hdf5/actions/runs/42217969285) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| nvhpc | [lin_nvhpc.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin_nvhpc.yml) | ✅ PASS | [42217969463](https://github.com/hdfeos/hdf5/actions/runs/42217969463) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| nvhpc | [lin-nvhpc-d.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-nvhpc-d.yml) | ✅ PASS | [42217969280](https://github.com/hdfeos/hdf5/actions/runs/42217969280) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |

### Options / Configuration

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Debug | [d.yml](https://github.com/hdfeos/hdf5/actions/workflows/d.yml) | ✅ PASS | [42217969252](https://github.com/hdfeos/hdf5/actions/runs/42217969252) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| Shared | [nbsd-f-sh.yml](https://github.com/hdfeos/hdf5/actions/workflows/nbsd-f-sh.yml) | ❌ FAIL | [42307968127](https://github.com/hdfeos/hdf5/actions/runs/42307968127) | [`8a010c3`](https://github.com/hdfeos/hdf5/commit/8a010c3) | 2026-11-06 22:52:55 |
| Leak | [lin-clang-s_l.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-clang-s_l.yml) | ✅ PASS | [42217968979](https://github.com/hdfeos/hdf5/actions/runs/42217968979) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |

### Options / Languages

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Fortran | [i386-alp-f.yml](https://github.com/hdfeos/hdf5/actions/workflows/i386-alp-f.yml) | ✅ PASS | [42238284824](https://github.com/hdfeos/hdf5/actions/runs/42238284824) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:37 |
| Fortran | [i386_alp_d_f.yml](https://github.com/hdfeos/hdf5/actions/workflows/i386_alp_d_f.yml) | ✅ PASS | [42238285324](https://github.com/hdfeos/hdf5/actions/runs/42238285324) | [`c7032c9`](https://github.com/hdfeos/hdf5/commit/c7032c9) | 2026-11-06 14:55:38 |
| Fortran | [nbsd-f.yml](https://github.com/hdfeos/hdf5/actions/workflows/nbsd-f.yml) | ❌ FAIL | [42307968175](https://github.com/hdfeos/hdf5/actions/runs/42307968175) | [`8a010c3`](https://github.com/hdfeos/hdf5/commit/8a010c3) | 2026-11-06 22:52:55 |
| Fortran | [s390x-lin-f.yml](https://github.com/hdfeos/hdf5/actions/workflows/s390x-lin-f.yml) | ✅ PASS | [42217969210](https://github.com/hdfeos/hdf5/actions/runs/42217969210) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| Java | [fbsd-f-j.yml](https://github.com/hdfeos/hdf5/actions/workflows/fbsd-f-j.yml) | ✅ PASS | [42217968927](https://github.com/hdfeos/hdf5/actions/runs/42217968927) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| Java | [arm64-fbsd-f-j.yml](https://github.com/hdfeos/hdf5/actions/workflows/arm64-fbsd-f-j.yml) | ✅ PASS | [42217971732](https://github.com/hdfeos/hdf5/actions/runs/42217971732) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| Java | [nbsd-f-j.yml](https://github.com/hdfeos/hdf5/actions/workflows/nbsd-f-j.yml) | ✅ PASS | [42187680183](https://github.com/hdfeos/hdf5/actions/runs/42187680183) | [`4bcfacb`](https://github.com/hdfeos/hdf5/commit/4bcfacb) | 2026-11-06 08:26:23 |
| Julia | [lin-jl.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-jl.yml) | ❌ FAIL | [42307968244](https://github.com/hdfeos/hdf5/actions/runs/42307968244) | [`8a010c3`](https://github.com/hdfeos/hdf5/commit/8a010c3) | 2026-11-06 22:52:55 |

### Options / Parallel

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| OpenMPI | [ompi.yml](https://github.com/hdfeos/hdf5/actions/workflows/ompi.yml) | ❌ FAIL | [42307968154](https://github.com/hdfeos/hdf5/actions/runs/42307968154) | [`8a010c3`](https://github.com/hdfeos/hdf5/commit/8a010c3) | 2026-11-06 22:52:55 |
| OpenMPI | [cyg-ninja-sh-ompi.yml](https://github.com/hdfeos/hdf5/actions/workflows/cyg-ninja-sh-ompi.yml) | ✅ PASS | [42247232685](https://github.com/hdfeos/hdf5/actions/runs/42247232685) | [`6342b8b`](https://github.com/hdfeos/hdf5/commit/6342b8b) | 2026-11-06 15:53:28 |
| OpenMPI 5 | [fbsd-ompi.yml](https://github.com/hdfeos/hdf5/actions/workflows/fbsd-ompi.yml) | ✅ PASS | [42217969180](https://github.com/hdfeos/hdf5/actions/runs/42217969180) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
| MPICH | [mac-ninja-clang-h-f-j-mpich.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-ninja-clang-h-f-j-mpich.yml) | ✅ PASS | [42286827165](https://github.com/hdfeos/hdf5/actions/runs/42286827165) | [`e3f5d7e`](https://github.com/hdfeos/hdf5/commit/e3f5d7e) | 2026-11-06 20:15:42 |
| MPICH | [s390x-lin-mpich.yml](https://github.com/hdfeos/hdf5/actions/workflows/s390x-lin-mpich.yml) | ✅ PASS | [42217971680](https://github.com/hdfeos/hdf5/actions/runs/42217971680) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| p | [lin-nvhpc-f-p.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-nvhpc-f-p.yml) | ✅ PASS | [42286827082](https://github.com/hdfeos/hdf5/actions/runs/42286827082) | [`e3f5d7e`](https://github.com/hdfeos/hdf5/commit/e3f5d7e) | 2026-11-06 20:15:42 |
| p | [lin-nvhpc-f-p-sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-nvhpc-f-p-sf.yml) | ✅ PASS | [42187681746](https://github.com/hdfeos/hdf5/actions/runs/42187681746) | [`4bcfacb`](https://github.com/hdfeos/hdf5/commit/4bcfacb) | 2026-11-06 08:26:24 |
| p | [win-ninja-icx-p.yml](https://github.com/hdfeos/hdf5/actions/workflows/win-ninja-icx-p.yml) | ❌ FAIL | [42266693422](https://github.com/hdfeos/hdf5/actions/runs/42266693422) | [`3a78cc7`](https://github.com/hdfeos/hdf5/commit/3a78cc7) | 2026-11-06 18:00:01 |

### Options / Thread-Safety

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| ts | [mac-ninja-clang-j-ompi-ts.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac-ninja-clang-j-ompi-ts.yml) | ✅ PASS | [42286827158](https://github.com/hdfeos/hdf5/actions/runs/42286827158) | [`e3f5d7e`](https://github.com/hdfeos/hdf5/commit/e3f5d7e) | 2026-11-06 20:15:42 |

### Options / VFDs

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| S3 | [mac26-sh-s3.yml](https://github.com/hdfeos/hdf5/actions/workflows/mac26-sh-s3.yml) | ✅ PASS | [42217971675](https://github.com/hdfeos/hdf5/actions/runs/42217971675) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:50 |
| Subfiling | [lin-icx-d-f-p-sf.yml](https://github.com/hdfeos/hdf5/actions/workflows/lin-icx-d-f-p-sf.yml) | ✅ PASS | [42187680404](https://github.com/hdfeos/hdf5/actions/runs/42187680404) | [`4bcfacb`](https://github.com/hdfeos/hdf5/commit/4bcfacb) | 2026-11-06 08:26:23 |

### Extra

| Test | Workflow | Result | Run | Commit | Date (UTC) |
| --- | --- | --- | --- | --- | --- |
| Interop. | [netcdf.yml](https://github.com/hdfeos/hdf5/actions/workflows/netcdf.yml) | ✅ PASS | [42217969291](https://github.com/hdfeos/hdf5/actions/runs/42217969291) | [`57f52b1`](https://github.com/hdfeos/hdf5/commit/57f52b1) | 2026-11-06 12:28:49 |
