# Elevator Pitch

Did you know that travelers often spend up to two full workdays planning and booking their trips?  ￼ This extensive planning can consume valuable time during the trip itself, leading to stress and missed opportunities.

Introducing RouteCraft, an AI-powered mobile application designed specifically for tourists visiting Medellín. RouteCraft addresses the common challenges travelers face: overwhelming choices, inefficient travel routes, and lack of real-time adaptability.

Our app dynamically generates personalized travel itineraries that adapt in real time to your interests, budget, and location. Whether you’re a solo adventurer seeking hidden gems, a family balancing kid-friendly activities, or a foodie exploring local cuisine, RouteCraft crafts the perfect itinerary for you.

Unlike traditional travel apps like TripAdvisor, which offer static recommendations, or Waze, which focuses solely on navigation, RouteCraft combines smart itinerary planning with live updates. It ensures that every experience is optimized, taking into account real-time traffic, weather conditions, and your evolving preferences.

By eliminating the hassle of manual planning, RouteCraft allows you to maximize your travel experience, ensuring that every moment of your trip is enjoyable and memorable.

Explore smarter and travel better with RouteCraft—your intelligent travel guide for an effortless and unforgettable journey in Medellín.

# High level design
![image](https://github.com/user-attachments/assets/7f1b1d98-fdbb-42cc-81f4-8eb1746d78b9)


# Product vision board 

https://drive.google.com/drive/folders/131FBMzp5hzTzp1WMFJGxiOxahZZwzvol?usp=drive_link

# first delivery 

https://docs.google.com/document/d/1LrJdDgksksWdsyuEBmzBTH7fbCO8mY1mNx-gV7OkoDM/edit?usp=share_link

# Requirements

FRO1: If the user enables geolocation, the application shall suggest a route based on their current location.

FRO2: If the user specifies their budget, the system shall adjust recommendations to activities and places within the indicated range.

FRO3: After the user completes a route, the application shall request a review of the visited places.

FRO4: If the user indicates their interests (art, gastronomy, nature, etc.), the system shall prioritize related places and activities in the recommendations.

FRO5: When the user enters a specific travel date, the application shall consider temporary events and festivals in the suggested route.

FRO6: If the user has mobility restrictions, the application shall provide routes with guaranteed accessibility.

FRO7: When the user requests a new route, the application shall avoid repeating places they have already visited, unless the user indicates otherwise.

PRO1: If the internet connection is unstable, the application shall allow access to previously saved routes.

PRO2: If there is high user demand, the application shall optimize system performance to ensure response times remain below 3 seconds.

UR01: If the user registers with social media, the application shall allow authentication using the chosen platform and synchronize account data.

FRO10: When the user rates a place, the application shall store the review and use it to improve future recommendations.

FRO8: If the user requests help, the application shall display relevant support information based on the request type.

FRO9: When the user uses advanced search, the system shall filter results based on selected criteria and display them within 2 seconds.

FRO11: When the user accesses their travel history, the application shall display previously saved routes.

FRO12: If the user requests restaurant recommendations, the application shall suggest nearby restaurants based on user preferences and current location.

PRO3: When the user requests transportation options, the application shall display available transport methods with estimated costs and travel times.

FRO13: If the user wants to make reservations, the application shall allow direct booking of restaurants and activities.

UR02: If the user enables notifications, the application shall send personalized reminders about upcoming events and route changes.

UR03: If the user wants to share their route, the application shall generate a shareable link or QR code.

FRO14: When the user checks travel statistics, the application could display graphical insights about past trips and preferences.

FRO15: If the user wants personalized souvenirs, the application could recommend customized merchandise based on visited places.

PRO5: If the user wants to connect with other travelers, the application could suggest users with similar travel preferences.

UR04: When the user engages in gamification, the application could grant rewards for completed activities.


# Mission
Facilitate unique and personalized tourist experiences in Medellín through the use of artificial intelligence, optimizing travel time, promoting local commerce and guaranteeing accessibility for all travelers.

# Vision
To be the leading application in smart tourism in Latin America, recognized for connecting travelers with authentic destinations, relevant experiences and local services in a sustainable, efficient and inclusive way.

# Slogan
"Explora tu mundo, nosotros trazamos el camino."

# Tipografía
Primaria: Poppins – Moderna, clara, versátil, excelente para interfaz móvil.

Secundaria: Roboto o Open Sans – Legibles, compatibles con dispositivos Android/iOS, ideales para bloques de texto y descripciones.

# Paleta de colores
Inspirada en Medellín, tecnología y aventura:

Verde Antioqueño (#2E8B57): naturaleza, accesibilidad y sostenibilidad.

Amarillo Mango (#FFC107): energía, turismo, alegría.

Azul Urbano (#1E88E5): tecnología, geolocalización, fiabilidad.

Gris Neutro (#9E9E9E): equilibrio, claridad visual.

Blanco (#FFFFFF): limpieza, claridad y modernidad.


# Logo
![image](https://github.com/user-attachments/assets/cbeec1f1-9b7a-4aa1-8c77-4e8fe8c44478)



Claro, Gerónimo. Aquí te explico cómo cada una de estas **tarjetas de usabilidad** se aplicaría directamente a **RouteCraft**, alineadas con sus funciones y contexto de uso:

---

### **1. Visibilidad del Estado del Sistema**
📊 **Aplicación en RouteCraft:**  
- Mostrar una barra de carga al generar rutas.
- Indicadores visuales al obtener datos de clima o tráfico.
- Confirmaciones al guardar rutas o enviar reseñas.

---

### **2. Utilizar el Lenguaje del Usuario**
🗣️ **Aplicación en RouteCraft:**  
- Usar frases como "Explora", "Mis rutas", "Añadir a favoritos", "Eventos cercanos", en vez de términos técnicos como “Solicitar API” o “Generar instancia de ruta”.
- Personalización del lenguaje para turistas (por ejemplo, palabras simples y localizadas).

---

### **3. Control y Libertad para el Usuario**
🚪 **Aplicación en RouteCraft:**  
- Botón de “Cancelar” mientras se genera una ruta.
- Opción para editar o eliminar rutas guardadas.
- Deshacer reseñas o reservas recién enviadas.

---

### **4. Consistencia y Estándares**
📏 **Aplicación en RouteCraft:**  
- Mantener la misma estructura de botones (color, forma, acción) en toda la app.
- Usar íconos reconocibles (como el de ubicación, calendario, favoritos) según estándares de iOS/Android.

---

### **5. Prevención de Errores**
🛡️ **Aplicación en RouteCraft:**  
- Desactivar el botón de “Buscar ruta” si no se ha dado ubicación ni preferencias.
- Confirmación previa al borrar rutas o cerrar sesión.
- Validar campos obligatorios al registrarse.

---

### **6. Minimizar la Carga de Memoria (Reconocimiento sobre Recuerdo)**
🧠 **Aplicación en RouteCraft:**  
- Mostrar historial de rutas en pantalla de inicio.
- Mostrar filtros activos (intereses, presupuesto, fechas) en la parte superior de la búsqueda.
- Uso de autocompletado y sugerencias de lugares frecuentes.

---

### **7. Flexibilidad y Eficiencia de Uso**
🚀 **Aplicación en RouteCraft:**  
- Accesos rápidos a "Mis rutas", "Favoritos", "Explorar cerca".
- Recomendaciones automáticas para usuarios frecuentes según historial.
- Widgets o accesos directos para usuarios avanzados.

---

### **8. Diálogos Estéticos y Diseño Minimalista**
✨ **Aplicación en RouteCraft:**  
- Interface limpia con enfoque en el mapa y recomendaciones.
- Menús colapsables, íconos bien espaciados, sin texto innecesario.
- Diseño adaptado para uso al aire libre o en movimiento.

---

### **9. Ayudar a Reconocer, Diagnosticar y Recuperarse de Errores**
🛠️ **Aplicación en RouteCraft:**  
- Mensajes claros como: “No se pudo obtener tu ubicación. Activa el GPS o intenta de nuevo.”
- Instrucciones para solucionar errores de conexión o login.

---

### **10. Ayuda y Documentación**
❓ **Aplicación en RouteCraft:**  
- Sección de ayuda con preguntas frecuentes como “¿Cómo guardar una ruta?” o “¿Qué hacer si no veo recomendaciones?”
- Tooltips sobre iconos (ej. “Este botón te muestra eventos en vivo”).
- Tutorial interactivo la primera vez que se abre la app.

---

¿Quieres que estas aplicaciones se documenten como parte de un **manual de diseño UX/UI** o prefieres que las agregue a una propuesta de guía de estilo más completa?


 

