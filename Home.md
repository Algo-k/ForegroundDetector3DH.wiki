# Welcome to the ForegroundDetector3DH wiki!
<br><br>
<div style="text-align: justify;">
This code target is only one class ( CppLibImaging::ForegroundDetector3DH) that conducts some calculations to produce the best "Foreground Color" for a background image or the best "Background Color" for a foreground entity like "Rich Text" or a set of colorful objects. I needed this class thus I created it and this project is still in progress.

This class is written in C++ CLR ( C++ .Net ) but you can migrate it to native C++ easily ( No license currently exists ).

Immediately after creating instance of this class you should call "ForegroundDetector3DH::Create" function to initialize the ForegroundDetector3DH instance.

## Algorithm

This class algorithm works base on a 3D Histogram. This 3D Histogram is a type of histogram that has 3 dimensions for Red, Green and Blue colors.
</div>
<br>
<div align="center">
    <img src="https://raw.githubusercontent.com/wiki/Algo-k/ForegroundDetector3DH/ThreeDH.jpg" alt="3d histogram" width="40%">
</div>
<br>
<div style="text-align: justify;">
Then algorithm calculates another histograms based on this histogram first it use a sharpness constant to control how much these color densities should have effect. The formula for the sharpness calculation is:
</div>
<br>

$$ 
Blunted_{r,g,b}= (Density_{r,g,b})^{Sharpness}
$$

<div style="text-align: justify;">
It means for when Sharpness Constant is near zero only existence of color in histogram is important because resulted value is always near 1 and when this constant is increasing the impact of the density of color is more considered. Then algorithm multiplies these blunted or sharped densities in distance of points of histogram from together and calculates summation of them.
</div>
<br>

$$
 Merit_{r1,g1,b1} = \sum_{r2,g2,b2}^{}Blunted_{r2,g2,b2}\times Distance(r1,g1,b1,r2,g2,b2)
$$

The formula of calculating $Distance(r1,g1,b1,r2,g2,b2)$ is also a specific, important and tunable formula. <br>
This formula consists of two parts colors distance and light level distance. It is calculating by p-norm for more information about p-norm see this [Link](https://en.wikipedia.org/wiki/Norm_(mathematics)).
The formula is:

$$\Delta r = r2 - r1$$

$$\Delta g = g2 - g1$$
 
$$\Delta b = b2 - b1$$

$$\Delta l = (r2 + g2 + b2) - (r1 + g1 + b1)$$

$$D=\left [ ((1-e_{l})\times \left|\Delta r \right|^{p}+(1-e_{l})\times \left|\Delta g \right|^{p}+(1-e_{l})\times \left|\Delta b \right|^{p}+e_{l}\times \left|\Delta l \right|^{p})^{\frac{1}{p}} \right ]^{d_{p}}$$

Where $p$ is p-Norm, $d_{p}$ is the "Distance Power" that when is greater than one causes greater distances have more effect and $e_{l}$ is the "Light Level Effect" that when is near one algorithm only consider Light Effect of colors and when is near zero does not mean that algorithm only consider different between colors but Lightness there has less effect.

## Usage

<div style="text-align: justify;">
You can test the algorithm by the tester program that is a C# WPF program. You can also change its parameter and manually tune it for deferent scenarios. Please note that this tester consider whole image and select a deferent color for whole the image but the text is placed almost in the center of image in real scenarios you can adapt it locally by controlling alpha parameter or consider only the region around the target object.
</div>

## Future

I wish this code will progress in future and welcome any suggestions or criticism or bug report.