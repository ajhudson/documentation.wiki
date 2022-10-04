# Plant UML

Website: [https://plantuml.com/](https://plantuml.com/) 

GitHub: [https://github.com/plantuml/plantuml](https://github.com/plantuml/plantuml)

Rider: [https://blog.jetbrains.com/dotnet/2020/10/06/create\-uml\-diagrams\-using\-plantuml/](https://blog.jetbrains.com/dotnet/2020/10/06/create-uml-diagrams-using-plantuml/) 

PumlGen: [https://github.com/pierre3/PlantUmlClassDiagramGenerator](https://github.com/pierre3/PlantUmlClassDiagramGenerator) 

```
dotnet tool install --global PlantUmlClassDiagramGenerator
```

Command example:

```
puml-gen C:\code\Titanium\backend\CrmBilling\CrmBilling.Infrastructure\DataAccess c:\plantuml\output\DataAccess -dir -ignore Private,Protected -createAssociation --allInOne
```

Look for `include.puml` and then copy it's contents and paste into the textbox at [https://www.plantuml.com/plantuml/uml/](https://www.plantuml.com/plantuml/uml/) 

Or if you download Java as per the instructions here: [https://plantuml.com/starting](https://plantuml.com/starting) then you can generate a `.png` file of UML using a command like:

```
java -jar plantuml.jar c:\plantuml\output\DataAccess\include.puml
```
