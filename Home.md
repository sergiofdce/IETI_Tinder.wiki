# Paleta de colores
La paleta de colores del proyecto es la siguiente:
- Claret 800F2F
- Raspberry CE2D4F
- Wisteria B0A7D7
- Vista Blue 8EA4D2
- Marian Blue 2F418F

![image](https://github.com/user-attachments/assets/ca52f17d-edf4-486f-9fb7-acbf94366762)

Para una mejor visualización de la paleta visitar el siguiente enlace:
https://coolors.co/800f2f-ce2d4f-e7a7f1-8ea4d2-2f418f

# Fuentes
Las fuentes del proyecto se han escogido cuidadosamente teniendo en cuenta la legibilidad y la familiaridad del usuario con las mismas.
### Fuente de los títulos: Funnel Display SemiBold 600
Ejemplo:

![image](https://github.com/user-attachments/assets/cdf37b12-b727-4966-a657-3e6283dc11dc)

Enlace: https://fonts.google.com/specimen/Funnel+Display?selection.family=Funnel+Display:wght@300..800|Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900
### Fuente de los contenidos: Roboto Light 300
Ejemplo:

![image](https://github.com/user-attachments/assets/20b7f85e-4e0c-47ba-abcd-9614a29c7899)

Enlace: https://fonts.google.com/specimen/Roboto?selection.family=Funnel+Display:wght@300..800|Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900

# Algoritmo
Nuestro algoritmo tiene en cuenta dos elementos: la cantidad de Likes que dan los usuarios y la distancia.
La cantidad de Likes que dan los usuarios pesa el 70% del orden y la distancia pesa el 30% restante. 

Este algoritmo pretende mostrar primero los usuarios que dan más Likes, evitando los usuarios más quisquillosos hacemos que el usuario final tenga más probabilidad de recibir un match.

Para calcular la distancia entre el usuario y el objetivo usamos la fórmula del semiverseno o Haversine:
https://es.wikipedia.org/wiki/F%C3%B3rmula_del_semiverseno