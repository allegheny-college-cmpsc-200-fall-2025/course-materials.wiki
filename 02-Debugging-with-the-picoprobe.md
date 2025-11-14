## Debugging in `VSCode`

`VSCode` contains a handy debugging menu for testing and walking through ("stepping through") a `C` or `Assembly`-language program. In this course, when you open the `Debugging` tab, a test should be configured for you.

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/1454facb-346c-409c-8140-38e67b802761)

To run the test, click the ![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/b4b04cc3-c152-4281-b6b1-c05a5ca4f201) button at the top of the `Debug` window.

This will run the program through `CMake`, a build system tool you installed during your system configuration _and_ should send the open program to the `picoprobe`, and _then_ the host Raspberry Pi Pico W device.

### Viewing program output

To view program output, we rely on the `Serial Monitor` extension to do two-way communication to a running debug session.

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/c9cd5b08-02c2-4de0-8b4f-612dbd9de734)

* Locate and select the `Serial Monitor` on the same bar which houses your `Terminal` session
* See the table below for correct `Port` selection

|Operating system | Port name |
|:----------------|:----------|
| `Mac OS` and `Windows` | `USB Serial Device` entry (will likely list a different `COM` port number) |
|`*nixes` | `tty` entry labeled with `ACM0` |

* Click `Start Monitoring` to begin listening to the test setup's output

#### Testing your serial connection
It's possible to test your `Serial Monitor` connection using _either_ the `Hello, Blinky` or `Hello World` assignments.

