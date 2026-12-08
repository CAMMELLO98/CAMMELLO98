### Hi, I'm Lorenzo

I'm a PhD student in Information Engineering at Università Politecnica delle Marche, in Ancona (Italy).
I started out in biology (bachelor's and master's), then slowly moved to programming and machine learning, and now that's most of what I do. Since 2026 I'm also doing a bachelor's in Mechanical Engineering alongside the PhD.

Most of my work is image analysis for a liquid crystals lab: I write Python code that takes microscope images and videos and turns them into numbers. When a script starts being used by other people in the lab, I try to turn it into a proper application with an interface, so nobody has to open the code to use it.

**What's here**

- [**StellaLC**](https://github.com/CAMMELLO98/StellaLC): a desktop app that finds liquid-crystal droplets in polarized microscope images and classifies them with machine learning. It started as a small script because I was tired of counting droplets by hand, and it grew into a full app with training, statistics, PDF reports and a Windows installer. In the latest version I added a small neural network (PyTorch) next to the classic classifier, to compare the two on exactly the same images.
- [**LC Optics Studio**](https://github.com/CAMMELLO98/LCOpticsStudio): a simulator of what liquid crystals look like under the polarizing microscope. You pick the material, the temperature and the cell thickness (or the droplet configuration), and it computes the birefringence, the interference colours and the image you would see. I wrote it to check quickly what to expect in the lab; the optics is done with Jones calculus in NumPy and tested against the known exact formulas and handbook refractive indices. Version 2.0 brings over everything from the Android version: more than 40 solid crystals, minerals and films, many light sources and custom spectra, analyzer angle, circular polarizers and compensator plates, and the inverse calculation from the observed colour. You can add your own materials and share them as JSON files, and it is packaged for the Microsoft Store as MSIX.
- [**LC Optics Pocket**](https://github.com/CAMMELLO98/LCOpticsPocket): the same simulator as an Android app, to have it on the phone in the lab. I ported the physics to plain Java and checked it case by case against the Python version. It has grown beyond liquid crystals: it also simulates more than 40 solid crystals, minerals and films up to 1 mm thick, many light sources (including lasers and custom emission spectra imported from a spectrometer), analyzer angle, circular polarizers and compensator plates as on a real microscope, and it solves the inverse problem: you tap the colour you see and it gives you the thickness or the birefringence of the sample. It runs offline, needs no permissions and is in English and Italian. It is built with the command-line Android tools, without Gradle or Android Studio.

**Tools I use most**

Python (NumPy, pandas, scikit-learn, OpenCV, scikit-image, PyTorch), PySide6/PyQt for GUIs, Java for Android, some TensorFlow, SQL and Linux.
During my master's I also did molecular dynamics and docking (GROMACS, AutoDock).

I speak Italian, English and Russian. I'm open to freelance work and remote collaborations: you can write to me at [fiorentini.lorenzo1998@gmail.com](mailto:fiorentini.lorenzo1998@gmail.com) or reach me on [LinkedIn](https://www.linkedin.com/in/lorenzo-fiorentini-b222a933b).
