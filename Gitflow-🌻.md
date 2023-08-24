# Explicacion basica sobre trabajar con Git y ramas

Definir un Gitflow propio es parte de elegir como un equipo va a trabajar en conjunto. Para el equipo de `Concesionaria` vamos a utilizar la siguiente estructura

![image](https://github.com/Instituto-Web-ExperienciaIT/Concesionaria/assets/68082746/6fab844a-8b36-4b4c-b108-845673078cfb)

El flujo normal va a ser, salimos de nuestro codigo local

- Lo subimos a una feature branch 
- Este pasa por desarollo (hacemos QA y pruebas aca)
- Cuando esta todo ok pasamos a master (prod)
- Una vez nuestro codigo se desplego en desarollo, salimos de esa rama devuelta

Si algo se rompe el master

- Salimos de master (actualizado)
- Hacemos un hotfix
- Pusheamos la rama hotfix directo a master