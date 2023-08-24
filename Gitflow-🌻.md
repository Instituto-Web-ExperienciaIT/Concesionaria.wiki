# Gitflow

Definir un Gitflow propio es parte de elegir como un equipo va a trabajar en conjunto. Para el equipo de `Concesionaria` vamos a utilizar la siguiente estructura

![image](https://github.com/Instituto-Web-ExperienciaIT/Concesionaria/assets/68082746/25646938-fc45-457d-a65c-9b9c4ba55f8b)

El flujo normal va a ser, salimos de nuestro codigo local

- Lo subimos a una feature branch 
- Este pasa por desarollo (hacemos QA y pruebas aca)
- Cuando esta todo ok pasamos a master (prod)
- Una vez nuestro codigo se desplego en desarollo, salimos de esa rama devuelta

Si algo se rompe el master

- Salimos de master (actualizado)
- Hacemos un hotfix
- Pusheamos la rama hotfix directo a master