# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App02/Images/Class%20Diagram.jpg" width="600"/>
<be>

### Console Screen Shot (12 Marks)

<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App02/Images/Console%20Screen%20Shot.jpg" width="400"/>
<br>

### Web Screen Shots (12 Marks)
   
    
### BMI Chart Used for Unit Testing
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Unit Testing (48 Marks)

<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App02/Images/Unit%20Testing.jpg" width="600"/>

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid unit selection between imperial and metric | choice = "yes" | Error Message | Error Message | Error Message: "INVALID NUMBER" |
| 02 | Invalid unit when entering inches | choice = 56 | Error Message | Error Message | Error Message: "Number must be between 0-12" |
| 03 | Invalid number when entering feet | choice = "feet" | Error Message | Error Message | Error Message: "INVALID NUMBER" |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension: Asks the user if they would like to run BMI calculator again
2. Extension: Extra testing - Blackbox Error testing/ Validation checks
3. Extension: Customised Colour Lines (used for BAME message), setup in Console Helper
4. Improvement: Could use restrictions of decimal places users can input
5. Improvement: Be able to exit after the calculation and go back to the home menu (to chose between Distance Converter and BMI Calculator
6. Improvement: Web interface started but incomplete / not fully functional
7. Limitation: Limited standardisation for BMI leading to difficulty for unit testing, especially for classification "Obese III"