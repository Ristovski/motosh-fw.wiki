```
$ FW=fw/sensorhubfw.bin renode motosh.resc
14:49:59.0397 [INFO] Loaded monitor commands from: /tmp/renode_1.11.0_portable/./scripts/monitor.py
14:49:59.6129 [INFO] Including script: /home/rafael/.usr/prog/motosh/sim/motosh.resc
14:49:59.6597 [INFO] Script: Loading fw/sensorhubfw.bin...
14:49:59.6720 [INFO] System bus created.
14:50:00.6921 [INFO] sysbus: Loaded SVD: /home/rafael/.usr/prog/motosh/sim/STM32L051x.svd. Name: STM32L051x. Description: STM32L051x.
14:50:00.9374 [INFO] sysbus: Logging already enabled: False. (26)
14:50:00.9378 [INFO] sysbus: Logging already enabled: True. (3)
14:50:00.9379 [INFO] sysbus: Logging already enabled: False.
14:50:00.9477 [INFO] sysbus: Logging already enabled: True. (2)
14:50:00.9478 [INFO] sysbus: Logging already enabled: False.
14:50:00.9523 [INFO] sysbus: Logging already enabled: True. (3)
14:50:00.9930 [INFO] machine-0: GDB server with all CPUs started on port :3333
14:50:01.9702 [INFO] flash: ReadUInt32 from 0x4 (unknown), returned 0x8000245.
14:50:01.9705 [INFO] flash: ReadUInt32 from 0x0 (unknown), returned 0x20001E8C.
14:50:01.9705 [INFO] cpu: Setting initial values: PC = 0x8000245, SP = 0x20001E8C.
14:50:01.9732 [INFO] machine-0: Machine started.
14:50:02.0537 [INFO] RCC_CR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.0548 [INFO] RCC_CR: [cpu: 0x8007350] WriteUInt32 to 0x0 (unknown), value 0x9A1.
14:50:02.1268 [INFO] RCC_CFGR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0xFFFFFFFF.
14:50:02.1269 [INFO] RCC_CFGR: [cpu: 0x8007350] WriteUInt32 to 0x0 (unknown), value 0x80FFC00C.
14:50:02.1281 [INFO] RCC_CR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.1282 [INFO] RCC_CR: [cpu: 0x8007350] WriteUInt32 to 0x0 (unknown), value 0x821.
14:50:02.1286 [INFO] RCC_CR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.1287 [INFO] RCC_CR: [cpu: 0x8007350] WriteUInt32 to 0x0 (unknown), value 0x8A1.
14:50:02.1297 [INFO] RCC_CFGR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0xFFFFFFFF.
14:50:02.1298 [INFO] RCC_CFGR: [cpu: 0x8007350] WriteUInt32 to 0x0 (unknown), value 0xFF02FFFF.
14:50:02.1312 [INFO] RCC_CFGR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0xFFFFFFFF.
14:50:02.1313 [INFO] RCC_CFGR: [cpu: 0x8007350] WriteUInt32 to 0x0 (unknown), value 0x1.
14:50:02.1340 [WARNING] sysbus: Read from an unimplemented register RCC:CCIPR (0x4002104C), returning a value from SVD: 0x0.
14:50:02.1348 [WARNING] sysbus: Write of value 0x0 to an unimplemented register RCC:CCIPR (0x4002104C) generated from SVD.
14:50:02.1351 [WARNING] sysbus: Invalid write of value 0x0 to a read-only register RCC:CIER (0x40021010) generated from SVD.
14:50:02.1354 [INFO] RCC_CR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.1355 [INFO] RCC_CR: [cpu: 0x8007350] WriteUInt32 to 0x0 (unknown), value 0x8A3.
14:50:02.1359 [INFO] RCC_CR: [cpu: 0x8007350] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.1362 [INFO] RCC_CR: [cpu: 0x80073A2] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.2188 [INFO] RCC_CR: [cpu: 0x80073B6] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (346)
14:50:02.2192 [INFO] RCC_CR: [cpu: 0x80073A2] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.3743 [INFO] RCC_CR: [cpu: 0x80073B6] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (665)
14:50:02.6844 [INFO] RCC_CR: [cpu: 0x80073A2] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (1334)
14:50:02.8419 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:02.8424 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:02.9974 [INFO] RCC_CR: [cpu: 0x80073B2] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:03.1552 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:03.3106 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:03.4658 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:03.6219 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:03.7796 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:03.9354 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:04.0935 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:04.2501 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:04.4074 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:04.5644 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:04.7196 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:04.8741 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:05.0300 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:05.1866 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:05.3441 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:05.5011 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:05.6564 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:05.8134 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:05.9692 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:06.1262 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:06.2837 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:06.4398 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:06.5952 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:06.7522 [INFO] RCC_CR: [cpu: 0x80073B4] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (667)
14:50:06.9069 [INFO] RCC_CR: [cpu: 0x80073AA] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (666)
14:50:06.9390 [INFO] RCC_CR: [cpu: 0x80073BE] ReadUInt32 from 0x0 (unknown), returned 0x8A1. (132)
14:50:06.9394 [INFO] RCC_CR: [cpu: 0x80073C0] ReadUInt32 from 0x0 (unknown), returned 0x8A1.
14:50:06.9395 [WARNING] sysbus: Read from an unimplemented register RCC:APB2ENR (0x40021034), returning a value from SVD: 0x0.
14:50:06.9397 [WARNING] sysbus: Write of value 0x80 to an unimplemented register RCC:APB2ENR (0x40021034) generated from SVD.
14:50:06.9397 [WARNING] sysbus: Read from an unimplemented register RCC:APB2ENR (0x40021034), returning a value from SVD: 0x0.
14:50:06.9398 [WARNING] sysbus: Write of value 0x1 to an unimplemented register RCC:APB2ENR (0x40021034) generated from SVD.
14:50:06.9398 [WARNING] sysbus: Read from an unimplemented register RCC:AHBENR (0x40021030), returning a value from SVD: 0x100.
14:50:06.9399 [WARNING] sysbus: Write of value 0x100100 to an unimplemented register RCC:AHBENR (0x40021030) generated from SVD.
14:50:06.9411 [WARNING] sysbus: [cpu: 0x800B0D2] (tag: 'Undocumented 1') ReadDoubleWord from non existing peripheral at 0xE0001000, returning 0x0.
14:50:06.9416 [WARNING] sysbus: [cpu: 0x800B0D2] (tag: 'Undocumented 1') WriteDoubleWord to non existing peripheral at 0xE0001000, value 0x1.
14:50:06.9489 [INFO] RCC_CFGR: [cpu: 0x8000426] ReadUInt32 from 0x0 (unknown), returned 0xFFFFFFFF.
14:50:06.9489 [WARNING] sysbus: Read from an unimplemented register RCC:ICSCR (0x40021004), returning a value from SVD: 0xB000.
14:50:06.9500 [INFO] RCC_CFGR: [cpu: 0x8000496] ReadUInt32 from 0x0 (unknown), returned 0x0.
14:50:06.9509 [INFO] RCC_CFGR: [cpu: 0x8000496] ReadUInt32 from 0x0 (unknown), returned 0xFFFFFFFF.
14:50:06.9516 [INFO] RCC_CFGR: [cpu: 0x8000496] ReadUInt32 from 0x0 (unknown), returned 0x0.
14:50:06.9554 [INFO] RCC_CFGR: [cpu: 0x8000538] ReadUInt32 from 0x0 (unknown), returned 0xFFFFFFFF.
14:50:06.9562 [INFO] RCC_CFGR: [cpu: 0x8000538] ReadUInt32 from 0x0 (unknown), returned 0x0.
14:50:06.9569 [INFO] RCC_CFGR: [cpu: 0x8000538] ReadUInt32 from 0x0 (unknown), returned 0xFFFFFFFF.
14:50:06.9573 [WARNING] sysbus: Read from an unimplemented register RCC:CCIPR (0x4002104C), returning a value from SVD: 0x0. (6)
14:50:06.9599 [INFO] DBGMCU_IDCODE: [cpu: 0x800063E] ReadUInt32 from 0x0 (unknown), returned 0x1457.
14:50:06.9599 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9600 [WARNING] sysbus: Write of value 0x1 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9600 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9601 [WARNING] sysbus: Write of value 0x0 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9601 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9602 [WARNING] sysbus: Write of value 0x2 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9602 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9602 [WARNING] sysbus: Write of value 0x0 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9603 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9603 [WARNING] sysbus: Write of value 0x4 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9604 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9604 [WARNING] sysbus: Write of value 0x0 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9605 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9605 [WARNING] sysbus: Write of value 0x80 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9605 [WARNING] sysbus: Read from an unimplemented register RCC:IOPRSTR (0x4002101C), returning a value from SVD: 0x0.
14:50:06.9606 [WARNING] sysbus: Write of value 0x0 to an unimplemented register RCC:IOPRSTR (0x4002101C) generated from SVD.
14:50:06.9611 [WARNING] sysbus: Read from an unimplemented register RCC:IOPENR (0x4002102C), returning a value from SVD: 0x0.
14:50:06.9612 [WARNING] sysbus: Write of value 0x2 to an unimplemented register RCC:IOPENR (0x4002102C) generated from SVD.
14:50:06.9615 [WARNING] sysbus: Read from an unimplemented register RCC:APB2ENR (0x40021034), returning a value from SVD: 0x0.
14:50:06.9616 [WARNING] sysbus: Write of value 0x1 to an unimplemented register RCC:APB2ENR (0x40021034) generated from SVD.
14:50:06.9623 [INFO] gpioPortB: [cpu: 0x8007670] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFFFFFFFF.
14:50:06.9623 [INFO] gpioPortB: [cpu: 0x8007670] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFFFFFF3F.
14:50:06.9626 [INFO] gpioPortB: [cpu: 0x8007670] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFFFFFF3F.
14:50:06.9627 [INFO] gpioPortB: [cpu: 0x8007670] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFFFFFF3F.
14:50:06.9628 [INFO] gpioPortB: [cpu: 0x80076B6] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9628 [INFO] gpioPortB: [cpu: 0x80076B6] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9628 [INFO] gpioPortB: [cpu: 0x80076B6] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9629 [INFO] gpioPortB: [cpu: 0x80076B6] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9667 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x8 (ExternalInterruptConfiguration1), returned 0x0.
14:50:06.9667 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x8 (ExternalInterruptConfiguration1), value 0x0.
14:50:06.9686 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x8 (ExternalInterruptConfiguration1), returned 0x0.
14:50:06.9687 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x8 (ExternalInterruptConfiguration1), value 0x1000.
14:50:06.9694 [INFO] exti: [cpu: 0x80006C4] ReadUInt32 from 0x0 (InterruptMask), returned 0x0.
14:50:06.9695 [INFO] exti: [cpu: 0x80006C4] WriteUInt32 to 0x0 (InterruptMask), value 0x0.
14:50:06.9707 [WARNING] sysbus: Read from an unimplemented register RCC:IOPENR (0x4002102C), returning a value from SVD: 0x0.
14:50:06.9707 [WARNING] sysbus: Write of value 0x1 to an unimplemented register RCC:IOPENR (0x4002102C) generated from SVD.
14:50:06.9710 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xEBFFFCFF.
14:50:06.9710 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x2BFFFCFF.
14:50:06.9710 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0x2BFFFCFF.
14:50:06.9711 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x2BFFFCFF.
14:50:06.9712 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9712 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9713 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9713 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9714 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x14 (ExternalInterruptConfiguration4), returned 0x0.
14:50:06.9714 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x14 (ExternalInterruptConfiguration4), value 0x0.
14:50:06.9715 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x14 (ExternalInterruptConfiguration4), returned 0x0.
14:50:06.9715 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x14 (ExternalInterruptConfiguration4), value 0x0.
14:50:06.9717 [INFO] exti: [cpu: 0x8000712] ReadUInt32 from 0x0 (InterruptMask), returned 0x0.
14:50:06.9717 [INFO] exti: [cpu: 0x8000712] WriteUInt32 to 0x0 (InterruptMask), value 0x0.
14:50:06.9722 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFFFFFF3F.
14:50:06.9723 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFFFFF33F.
14:50:06.9723 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFFFFF33F.
14:50:06.9724 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFFFFF33F.
14:50:06.9724 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9725 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9725 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9726 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9726 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0xC (ExternalInterruptConfiguration2), returned 0x0.
14:50:06.9727 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0xC (ExternalInterruptConfiguration2), value 0x0.
14:50:06.9727 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0xC (ExternalInterruptConfiguration2), returned 0x0.
14:50:06.9728 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0xC (ExternalInterruptConfiguration2), value 0x10.
14:50:06.9728 [INFO] exti: [cpu: 0x800075C] ReadUInt32 from 0x0 (InterruptMask), returned 0x0.
14:50:06.9729 [INFO] exti: [cpu: 0x800075C] WriteUInt32 to 0x0 (InterruptMask), value 0x0.
14:50:06.9732 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFFFFF33F.
14:50:06.9732 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFFCFF33F.
14:50:06.9733 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFFCFF33F.
14:50:06.9733 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFFCFF33F.
14:50:06.9734 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9734 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9735 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9735 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9736 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x10 (ExternalInterruptConfiguration3), returned 0x0.
14:50:06.9736 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x10 (ExternalInterruptConfiguration3), value 0x0.
14:50:06.9737 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x10 (ExternalInterruptConfiguration3), returned 0x0.
14:50:06.9737 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x10 (ExternalInterruptConfiguration3), value 0x100.
14:50:06.9738 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x0 (InterruptMask), returned 0x0.
14:50:06.9738 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x0 (InterruptMask), value 0x0.
14:50:06.9739 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x4 (EventMask), returned 0x0.
14:50:06.9739 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x4 (EventMask), value 0x0.
14:50:06.9739 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x0 (InterruptMask), returned 0x0.
14:50:06.9740 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x0 (InterruptMask), value 0x400.
14:50:06.9740 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x8 (RisingTriggerSelection), returned 0x0.
14:50:06.9740 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x8 (RisingTriggerSelection), value 0x0.
14:50:06.9741 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0xC (FallingTriggerSelection), returned 0x0.
14:50:06.9741 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0xC (FallingTriggerSelection), value 0x0.
14:50:06.9741 [INFO] exti: [cpu: 0x800864C] ReadUInt32 from 0x8 (RisingTriggerSelection), returned 0x0.
14:50:06.9742 [INFO] exti: [cpu: 0x800864C] WriteUInt32 to 0x8 (RisingTriggerSelection), value 0x400.
14:50:06.9742 [INFO] exti: [cpu: 0x800864C] ReadUInt32 from 0xC (FallingTriggerSelection), returned 0x0.
14:50:06.9742 [INFO] exti: [cpu: 0x800864C] WriteUInt32 to 0xC (FallingTriggerSelection), value 0x400.
14:50:06.9745 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFFCFF33F.
14:50:06.9746 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FF33F.
14:50:06.9746 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FF33F.
14:50:06.9747 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FF33F.
14:50:06.9747 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9747 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9748 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9748 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9751 [INFO] syscfg: [cpu: 0x80074A8] ReadUInt32 from 0x10 (ExternalInterruptConfiguration3), returned 0x100.
14:50:06.9751 [INFO] syscfg: [cpu: 0x80074A8] WriteUInt32 to 0x10 (ExternalInterruptConfiguration3), value 0x100.
14:50:06.9751 [INFO] syscfg: [cpu: 0x80074A8] ReadUInt32 from 0x10 (ExternalInterruptConfiguration3), returned 0x100.
14:50:06.9752 [INFO] syscfg: [cpu: 0x80074A8] WriteUInt32 to 0x10 (ExternalInterruptConfiguration3), value 0x1100.
14:50:06.9752 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x0 (InterruptMask), returned 0x400.
14:50:06.9753 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x0 (InterruptMask), value 0x400.
14:50:06.9753 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x4 (EventMask), returned 0x0.
14:50:06.9753 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x4 (EventMask), value 0x0.
14:50:06.9754 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x0 (InterruptMask), returned 0x400.
14:50:06.9754 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x0 (InterruptMask), value 0xC00.
14:50:06.9754 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x8 (RisingTriggerSelection), returned 0x400.
14:50:06.9755 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x8 (RisingTriggerSelection), value 0x400.
14:50:06.9755 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0xC (FallingTriggerSelection), returned 0x400.
14:50:06.9755 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0xC (FallingTriggerSelection), value 0x400.
14:50:06.9756 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x8 (RisingTriggerSelection), returned 0x400.
14:50:06.9756 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x8 (RisingTriggerSelection), value 0xC00.
14:50:06.9756 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0xC (FallingTriggerSelection), returned 0x400.
14:50:06.9757 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0xC (FallingTriggerSelection), value 0xC00.
14:50:06.9759 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0x2BFFFCFF.
14:50:06.9760 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x2B3FFCFF.
14:50:06.9760 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0x2B3FFCFF.
14:50:06.9761 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x2B3FFCFF.
14:50:06.9761 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9761 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9762 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9762 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9763 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x10 (ExternalInterruptConfiguration3), returned 0x1100.
14:50:06.9763 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x10 (ExternalInterruptConfiguration3), value 0x100.
14:50:06.9763 [INFO] syscfg: [cpu: 0x8007494] ReadUInt32 from 0x10 (ExternalInterruptConfiguration3), returned 0x100.
14:50:06.9764 [INFO] syscfg: [cpu: 0x8007494] WriteUInt32 to 0x10 (ExternalInterruptConfiguration3), value 0x100.
14:50:06.9764 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x0 (InterruptMask), returned 0xC00.
14:50:06.9765 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x0 (InterruptMask), value 0x400.
14:50:06.9765 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x4 (EventMask), returned 0x0.
14:50:06.9765 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x4 (EventMask), value 0x0.
14:50:06.9766 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x0 (InterruptMask), returned 0x400.
14:50:06.9766 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x0 (InterruptMask), value 0xC00.
14:50:06.9766 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0x8 (RisingTriggerSelection), returned 0xC00.
14:50:06.9767 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0x8 (RisingTriggerSelection), value 0x400.
14:50:06.9767 [INFO] exti: [cpu: 0x800861C] ReadUInt32 from 0xC (FallingTriggerSelection), returned 0xC00.
14:50:06.9767 [INFO] exti: [cpu: 0x800861C] WriteUInt32 to 0xC (FallingTriggerSelection), value 0x400.
14:50:06.9768 [INFO] exti: [cpu: 0x800865A] ReadUInt32 from 0x8 (RisingTriggerSelection), returned 0x400.
14:50:06.9768 [INFO] exti: [cpu: 0x800865A] WriteUInt32 to 0x8 (RisingTriggerSelection), value 0xC00.
14:50:06.9771 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0x2B3FFCFF.
14:50:06.9772 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x283FFCFF.
14:50:06.9772 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0x283FFCFF.
14:50:06.9773 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x293FFCFF.
14:50:06.9773 [INFO] gpioPortA: [cpu: 0x8007692] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x0.
14:50:06.9774 [INFO] gpioPortA: [cpu: 0x8007692] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x0.
14:50:06.9774 [INFO] gpioPortA: [cpu: 0x8007692] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x0.
14:50:06.9775 [INFO] gpioPortA: [cpu: 0x8007692] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x3000000.
14:50:06.9784 [INFO] gpioPortA: [cpu: 0x8007692] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9790 [INFO] gpioPortA: [cpu: 0x8007692] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9792 [INFO] gpioPortA: [cpu: 0x8007692] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9792 [INFO] gpioPortA: [cpu: 0x8007692] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9793 [INFO] gpioPortA: [cpu: 0x8007692] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9793 [INFO] gpioPortA: [cpu: 0x8007692] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9793 [INFO] gpioPortA: [cpu: 0x8007692] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9794 [INFO] gpioPortA: [cpu: 0x8007692] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9795 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0x293FFCFF.
14:50:06.9796 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x290FFCFF.
14:50:06.9796 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0x290FFCFF.
14:50:06.9797 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0x291FFCFF.
14:50:06.9797 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x3000000.
14:50:06.9797 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x3000000.
14:50:06.9798 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x3000000.
14:50:06.9798 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x3300000.
14:50:06.9798 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9799 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9799 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9799 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9800 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9800 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9800 [INFO] gpioPortA: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x24000000.
14:50:06.9801 [INFO] gpioPortA: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x24000000.
14:50:06.9812 [INFO] gpioPortA: [cpu: 0x8000924] WriteUInt16 to 0x28 (GPIOx_AFRH+0x4), value 0x400.
14:50:06.9813 [WARNING] gpioPortA: Unhandled read from offset 0x28.
14:50:06.9815 [WARNING] gpioPortA: Unhandled write to offset 0x28, value 0x400.
14:50:06.9816 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FF33F.
14:50:06.9817 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FF333.
14:50:06.9817 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FF333.
14:50:06.9818 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FF337.
14:50:06.9818 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x0.
14:50:06.9818 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x0.
14:50:06.9819 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x0.
14:50:06.9819 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0xC.
14:50:06.9820 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9820 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9820 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9821 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9821 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9822 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9822 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9822 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9823 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FF337.
14:50:06.9823 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FF037.
14:50:06.9824 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FF037.
14:50:06.9824 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FF137.
14:50:06.9824 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0xC.
14:50:06.9825 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0xC.
14:50:06.9825 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0xC.
14:50:06.9826 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x30C.
14:50:06.9826 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9826 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9827 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9827 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9828 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9828 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9828 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9829 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9849 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FF137.
14:50:06.9850 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FC137.
14:50:06.9851 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FC137.
14:50:06.9851 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0FD137.
14:50:06.9852 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x30C.
14:50:06.9852 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x30C.
14:50:06.9853 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x30C.
14:50:06.9853 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x130C.
14:50:06.9853 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9854 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x0.
14:50:06.9854 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x0.
14:50:06.9855 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x40.
14:50:06.9855 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9856 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x0.
14:50:06.9856 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x0.
14:50:06.9856 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x1000.
14:50:06.9857 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0FD137.
14:50:06.9858 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0F1137.
14:50:06.9858 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x0 (GPIOx_MODE), returned 0xFF0F1137.
14:50:06.9858 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x0 (GPIOx_MODE), value 0xFF0F5137.
14:50:06.9859 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x130C.
14:50:06.9859 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x130C.
14:50:06.9859 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0x8 (GPIOx_OSPEEDR), returned 0x130C.
14:50:06.9860 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0x8 (GPIOx_OSPEEDR), value 0x530C.
14:50:06.9860 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x40.
14:50:06.9861 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0x40.
14:50:06.9861 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt16 from 0x4 (GPIOx_OTYPER), returned 0x40.
14:50:06.9861 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt16 to 0x4 (GPIOx_OTYPER), value 0xC0.
14:50:06.9862 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x1000.
14:50:06.9862 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x1000.
14:50:06.9862 [INFO] gpioPortB: [cpu: 0x800765C] ReadUInt32 from 0xC (GPIOx_PUPDR), returned 0x1000.
14:50:06.9863 [INFO] gpioPortB: [cpu: 0x800765C] WriteUInt32 to 0xC (GPIOx_PUPDR), value 0x5000.
14:50:06.9864 [INFO] gpioPortB: [cpu: 0x8004860] WriteUInt32 to 0x18 (GPIOx_BSRR), value 0x40.
14:50:06.9866 [INFO] gpioPortB: [cpu: 0x8004860] WriteUInt32 to 0x18 (GPIOx_BSRR), value 0x80.
14:50:06.9866 [INFO] gpioPortB: [cpu: 0x8004860] ReadUInt16 from 0x10 (GPIOx_IDR), returned 0xC0.
14:50:06.9867 [INFO] gpioPortB: [cpu: 0x8004942] WriteUInt16 to 0x28 (GPIOx_AFRH+0x4), value 0x40.
14:50:06.9867 [WARNING] gpioPortB: Unhandled read from offset 0x28.
14:50:06.9868 [WARNING] gpioPortB: Unhandled write to offset 0x28, value 0x40.
14:50:08.3272 [INFO] machine-0: Machine paused.
14:50:08.3605 [INFO] machine-0: Disposed.
```