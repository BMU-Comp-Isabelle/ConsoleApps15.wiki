# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App03/images/UML_CaseDiagram.jpeg" width="650"/>

### UML: Class Diagram (16 Marks)
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App03/images/UML_ClassDiagram.jpeg" width="650"/>

## Testing
### Example Screen Shots (36 Marks)
<p float="left">
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App03/images/Console1.jpeg" width="300"/>
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App03/images/Console2.jpeg" width="300"/>
</p>

### Results of Unit Testing (44 Marks)
<img src="https://github.com/BMU-Comp-Isabelle/ConsoleApps15/blob/master/ConsoleAppProject/App03/images/unitTestingSS.jpeg" width="250"/>

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid unit when entering > 100 for marks | choice = "101" | Error Message | Error Message | Error Message: "Number must be between 0-100" |
| 02 | Invalid unit when entering < 0 for marks | choice = "-1" | Error Message | Error Message | Error Message: "Number must be between 0-100" |
| 03 | Invalid unit when entering marks | choice = "ten" | Error Message | Error Message | Error Message: "INVALID NUMBER" |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation