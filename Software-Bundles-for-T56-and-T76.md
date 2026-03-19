# Installing a Software Bundle on T76

https://github.com/user-attachments/assets/9e3aea22-8bbd-4f52-b706-9db4400f1f7b

# Where to get T56 or T76 Software Bundles?

The easiest way to get Software Bundle is to clone the https://github.com/Kreeblah/XGecu_Software repo (`git clone https://github.com/Kreeblah/XGecu_Software`) or download the bundle directly from the repo. Visual Minipro will verify the SHA for the [v13 of Software Bundles](https://github.com/Kreeblah/XGecu_Software/tree/master/Xgpro/13) before installation. If you want to install a newer (or an older) version of the bundle you still can but the SHA won't be verified. 

Alternatively, you can download Software Bundles from the official XGecu website. 

# Why do I need to install a Software Bundle for T56 and T76 programmers?

As opposed to the T48 or earlier programmers, the T56 and T76 XGecu programmers do not have built-in algorithms to handle chip programming and logic IC testing. Instead, the algorithms are sent to the programmer each time any of these operations takes place. Software Bundle Installation prepares algorithms and stores them in the application folder for later use. Note that, the algorithms need to match the installed firmware, so the firmware will be updated if the bundle firmware version differs from the installed version. 

# How to update my T56 or T76 programmer firmware?

Software Bundles for T56 and T76 programmers contain algorithms and firmware. Installing a software bundle automatically updates the programmer firmware if the bundle firmware version differs from the installed version.
