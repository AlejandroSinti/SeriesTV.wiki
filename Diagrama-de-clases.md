Este es el diagrama de clases del trabajo de las series de TV:
https://app.genmymodel.com/api/projects/_bwI2gPp_Ee2JlLbgf0QSMg/diagrams/_bwI2g_p_Ee2JlLbgf0QSMg/svg

# Glosario
## Serie: 
-La clase serie tiene como atributos ImagenRepresentativa,Nombre y Categoría ademas de estar relacionada con cada uno de los otras clases, es la clase central de todo el proyecto en la que hay una relación **Serie-Actores** por agregación ya que los actores no dependen de estar en una serie y viceversa donde Serie esta relacionada de 1 a muchos con Actores, la relación **Serie-Plataforma** se relaciona por agregación ya que cada una puede llegar a ser independiente de la otra y esta relacionada de 1 a muchos la relación **Serie-Director** su asociación es por composición porque sin director no puede haber serie y su relación es de 0 a 1 y por ultimo la relación entre **Serie-Episodios** su asociación es de composición ya que los episodios son parte de la serie y no pueden estar esta ademas de estar relacionados por muchos.
## Director:
-La clase director tiene como atributos NombreDirectores,Fotografia,Descripción,SeriesDirigidas y tiene 3 asociaciones con que son **Director-Episodios** la cual esta relacionada por composición ya que no pueden haber episodios sin un director y son de 1 a muchos, otra relación es **Director-Actores** esta relación se da por medio de herencia ya que comparten casi los mismos atributos y es de 1 a muchos y por ultimo **Director-Serie** la cual se da por composición ya que sin director no hay serie ya que son los que dirigen los episodios y esta relacionada de 0 a 1.
## Actores:
-La clase actores tiene los mismos atributos que director a excepción de SeriesDirigidas que cambia por SeriesActuadas esta relacionada con **Actores-Director** por herencia ya que tienen los mismos atributos ademas de ser de 1 a muchos también tiene la relación de **Actores-Serie** por agregación ya que  si se llagara a eliminar los actores la serie seguiría existiendo su relación es de 1.
## Episodios:
-La clase episodios tiene como atributos nombre,resumen y duración y esta relacionada con **Episodios-Director** por composición ya que un episodio no se puede crear sin un director ademas de ser de 1 a muchos otra relación es **Episodios-Serie** la cual esta asociada por composición ya que no pueden existir una sin la otra y su relación es de 1.
## Plataforma:
-La clase plataforma tiene como atributos nombre,sitioweb,planes y precio y su única relación es **Plataforma-Series** por agregación ya que cada una son independientes de la otra y pueden existir sin, su relación es de muchos.
