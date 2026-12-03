# Modelo BIM · `.ifc`

IFC4 de texto. Para que el modelo sirva después para calcular:

- `IfcColumn` y `IfcBeam` como `IfcExtrudedAreaSolid`, extruidos a lo largo de su eje, con perfil `IfcRectangleProfileDef`, `IfcCircleProfileDef` o `IfcIShapeProfileDef`.
- `IfcSlab` como contorno horizontal extruido en vertical.
- Material con `IfcRelAssociatesMaterial`, con «Acero» u «Hormigon» en el nombre.
- Elementos dentro de su `IfcBuildingStorey` y unidades declaradas.

Escribirlo a mano es frágil: conviene que la IA haga un programa que lo genere (por ejemplo, con `ifcopenshell`).
