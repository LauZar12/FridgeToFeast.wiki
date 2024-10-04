# Revisión autocritica

## **Usabilidad**

### Aspectos Cumplidos:

- Formularios de usuario amigables(forms): Los formularios utilizan clases CSS para mejorar la experiencia del usuario, lo cual facilita la interacción.

- Interfaz visual para estadísticas(statistic/Views): La implementación de visualizaciones gráficas usando Matplotlib para mostrar datos como los ingredientes más usados proporciona una interfaz más amigable e intuitiva para los usuarios​.

- Interfaz de historial (recipe/views): La vista de historial de recetas ofrece un diseño claro, facilitando a los usuarios el acceso a sus recetas anteriores​.

- Registro y autenticación personalizados(user/authentication)​(user/views): La personalización del registro y el login mejora la experiencia del usuario al permitir que use su correo electrónico como nombre de usuario​.

### Aspectos a Mejorar:

- Mensajes de error y validación: Implementar mensajes de error más descriptivos y validaciones del lado del cliente para mejorar la retroalimentación inmediata al usuario como también la creación de ingredientes.

Áreas para inversión:

- Herramientas de diseño UI/UX: Invertir en herramientas avanzadas de diseño y pruebas de usuario para mejorar la interfaz y la experiencia del usuario.

## **Compatibilidad**

### Aspectos Cumplidos:

- Django como Framework: Usar Django y seguir sus patrones de diseño para ayudar a mantener la compatibilidad con diversas bases de datos y sistemas operativos

### Aspectos a Mejorar:

- Pruebas de compatibilidad entre navegadores: Asegurar que todas las funciones sean compatibles con todos los navegadores modernos.

### Áreas para Inversión:

- Herramientas de prueba de compatibilidad: Invertir en software o servicios que permitan realizar pruebas automatizadas en múltiples navegadores y dispositivos.

## **Rendimiento**

### Aspectos Cumplidos:

- Optimización de consultas: Uso adecuado de la ORM de Django para gestionar la base de datos de manera eficiente.

### Aspectos a Mejorar:

- Carga y tiempos de respuesta del servidor: Asegurar que los tiempos de carga sean mínimos incluso bajo carga mediante pruebas de estrés.

### Áreas para Inversión:

- Mejoras en la infraestructura: Invertir en servidores más potentes o en servicios en la nube que puedan escalar según la demanda para manejar picos de tráfico.

## **Seguridad**

### Aspectos Cumplidos:

- Autenticación personalizada(user/authentication): El backend de autenticación personalizado que utiliza el correo electrónico para login aumenta la seguridad al evitar dependencias de nombres de usuario comunes​.

### Aspectos a Mejorar:

- Almacenamiento de contraseñas: Asegurar que las contraseñas se almacenen utilizando técnicas robustas de hashing y salting.
Protección contra ataques comunes: Implementar protecciones contra ataques como CSRF y XSS.

- Almacenamiento seguro de API Keys(recipe/openAPIadapter): Asegurar que las claves de API están almacenadas de manera segura y no están expuestas en el código​.


### Áreas para Inversión:

- Auditorías de seguridad: Realizar auditorías de seguridad regulares y pruebas de penetración para identificar y mitigar vulnerabilidades.

# Aplicación de patrón de diseño de Python.

## 1. Aplicando el Patrón Decorator a los Formularios:
El objetivo del Patrón Decorator es agregar funcionalidades dinámicas a los formularios (como validaciones adicionales) sin modificar la clase base del formulario. Esto es útil si queremos agregar validaciones específicas según el tipo de receta o ingrediente.
### Cambios realizados:
FormValidationDecorator es un decorador que añade validaciones personalizadas dinámicamente, sin modificar directamente las clases de formulario. Esto permite agregar más flexibilidad y manejo condicional sin tocar la estructura de la clase original.

``` python
from django import forms
from django.utils.translation import gettext_lazy as _

# Decorador para agregar validaciones adicionales al formulario
class FormValidationDecorator:
    def _init_(self, form):
        self.form = form

    def add_validation(self, field, error_message):
        if not self.form.cleaned_data.get(field):
            self.form.add_error(field, error_message)

    def is_valid(self):
        return self.form.is_valid()


class RecipeForm(forms.Form):
    details = forms.CharField(
        widget=forms.TextInput(attrs={'placeholder': 'E.g. "20 minutes to prepare", "for a celebration", etc.'}),
        max_length=100,
        required=False,
        label="Any specific requests? (preparation time, length, complexity, etc.)",
    )

    def __create_tuples(lst):
        return [(elem, elem) for elem in lst]

    preference = forms.ChoiceField(
        required=False,
        choices=__create_tuples([
            _("Any kind of cuisine"),
            _("African"),
            _("Caribbean"),
            _("Central American"),
            _("Central European"),
            _("Chinese"),
            _("East Asian"),
            _("Eastern European"),
            _("German"),
            _("Indian"),
            _("North American"),
            _("Northern European"),
            _("Oceanic"),
            _("South American"),
            _("South Asian"),
            _("South Eastern European"),
            _("Southern European"),
            _("Western European"),
        ]),
        label="What kind of cuisine are you looking for?",
    )

    portions = forms.ChoiceField(
        required=False,
        choices=__create_tuples([
            _("1 person"),
            _("2 people"),
            _("3 people"),
            _("4 people"),
            _("5 people"),
            _("6 people"),
            _("7 people"),
            _("8 people"),
            _("9 people"),
            _("+10 people"),
        ]),
        label="How many people is the recipe for?",
    )


class IngredientForm(forms.ModelForm):
    class Meta:
        model = Ingredient
        fields = ['name']
```
**Código antigüo:**

``` python
from django import forms
from django.utils.translation import gettext_lazy as _
from .models import Ingredient

class RecipeForm(forms.Form):
  details = forms.CharField(
    widget=forms.TextInput(attrs={'placeholder': 'E.g. "20 minutes to prepare", "for a celebration", etc.'}),
    max_length=100,
    required=False,
    label="Any specific requests? (preparation time, length, complexity, etc.)",
  )

  def __create_tuples(lst):
      return [(elem, elem) for elem in lst]

  #Preferences to have in mind for that recipe.
  preference = forms.ChoiceField(
    required=False,
    # I got the list from here: https://en.wikipedia.org/wiki/List_of_cuisines
    choices=__create_tuples([
        _("Any kind of cuisine"),
        _("African"),
        _("Caribbean"),
        _("Central American"),
        _("Central European"),
        _("Chinese"),
        _("East Asian"),
        _("Eastern European"),
        _("German"),
        _("Indian"),
        _("North American"),
        _("Northern European"),
        _("Oceanic"),
        _("South American"),
        _("South Asian"),
        _("South Eastern European"),
        _("Southern European"),
        _("Western European"),
    ]),
    label="What kind of cuisine are you looking for?",
  )
  #Portion size for the recipe
  portions = forms.ChoiceField(
    required=False,
    choices=__create_tuples([
        _("1 person"),
        _("2 people"),
        _("3 people"),
        _("4 people"),
        _("5 people"),
        _("6 people"),
        _("7 people"),
        _("8 people"),
        _("9 people"),
        _("+10 people"),
    ]),
    label="How many people is the recipe for?",
  )



class IngredientForm(forms.ModelForm):
    class Meta:
        model = Ingredient
        fields = ['name']
```
_La idea de cambiar el código actual, que utiliza el Patrón Factory Method, al Patrón Decorator tiene que ver con mejorar la extensibilidad y flexibilidad del código, especialmente en casos donde se necesita agregar funcionalidades adicionales o modificar el comportamiento del formulario sin alterar su estructura básica._

### 1. Problema con el Factory Method en este contexto
El código actual utiliza el Factory Method para crear los campos del formulario. Esto está bien cuando solo se quiere generar campos estandarizados y no hay muchos cambios dinámicos en su funcionalidad. Sin embargo, si en el futuro quieres:
### 2. Ventajas del Patrón Decorator
El Patrón Decorator te permite extender o modificar el comportamiento de un formulario existente sin alterar su estructura interna. Esto es especialmente útil cuando:

# Inversion de dependencias

Antes de aplicar el principio DIP, la función create_ingredient interactúa directamente con el modelo Ingredient para crear y guardar ingredientes en la base de datos. Esto hace que la función esté acoplada a los detalles de implementación del modelo, lo cual dificulta cambiar la lógica o realizar pruebas unitarias.

``` python
@login_required
def create_ingredient(request):
    if request.method == "POST":
        new_name = request.POST.get("name")
        quantity = request.POST.get("quantity")
        unit = request.POST.get("unit")
        if new_name == "":
            ingredients = Ingredient.objects.all()
            return render(
                request, "list_ingredients.html", {"ingredients": ingredients, "error": "Title and description is required"}
            )
        ingredient = Ingredient(name=new_name, user=request.user, quantity=quantity, unit=unit)
        ingredient.save()
        return redirect("/kitchen/")
    else:
        return redirect("/kitchen/")
```
En este código, la función tiene dos responsabilidades:

1. Gestionar la lógica de creación del ingrediente.
2. Manipular la base de datos directamente a través del modelo Ingredient.

## Refactorización para Aplicar DIP
### Paso 1: Crear una Clase de Servicio

Creamos una clase IngredientService que encapsule la lógica de creación de ingredientes, separando la interacción directa con el modelo. Esto permite que la lógica de creación sea fácilmente modificable o reemplazable sin afectar la vista.

``` python
class IngredientService:
    def create_ingredient(self, name, quantity, unit, user):
        if not name:
            raise ValueError("El nombre es obligatorio")
        ingredient = Ingredient(name=name, quantity=quantity, unit=unit, user=user)
        ingredient.save()
        return ingredient

```
### Paso 2: Modificar la Función create_ingredient para Usar el Servicio

Refactorizamos la función create_ingredient para depender de IngredientService en lugar de interactuar directamente con el modelo. De esta forma, la función es más flexible y podemos modificar la lógica del servicio sin cambiar el código de la vista.


``` python
from .models import IngredientService

@login_required
def create_ingredient(request, ingredient_service=IngredientService()):
    if request.method == "POST":
        new_name = request.POST.get("name")
        quantity = request.POST.get("quantity")
        unit = request.POST.get("unit")
        
        try:
            ingredient_service.create_ingredient(new_name, quantity, unit, request.user)
        except ValueError as e:
            ingredients = Ingredient.objects.filter(user=request.user)
            return render(
                request, "list_ingredients.html", {"ingredients": ingredients, "error": str(e)}
            )

        return redirect("/kitchen/")
    else:
        return redirect("/kitchen/")

``` 

### Beneficios del Cambio:

**Desacoplamiento**: La función ya no depende directamente del modelo Ingredient, lo que facilita cambiar la lógica de creación de ingredientes sin tocar la vista.

**Testeabilidad**: Ahora es posible inyectar una versión mock del IngredientService para realizar pruebas unitarias sin necesidad de interactuar con la base de datos.

**Flexibilidad**: Si en el futuro la lógica de creación de ingredientes cambia, solo es necesario modificar el servicio, manteniendo la vista intacta.


## Normalización de modelos

### paso 1: Separar Ingredientes de Recetas
 
Crearemos una nueva clase Ingredient que representará los ingredientes de forma independiente.

``` python
from django.db import models

class Ingredient(models.Model):
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name
``` 

### paso 2:Establecer una Relación Muchos-a-Muchos

Dado que una receta puede tener muchos ingredientes y un ingrediente puede estar en muchas recetas, utilizaremos una relación muchos-a-muchos.

``` python
from django.db import models
from django.conf import settings

class Recipe(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name='recipes')
    title = models.CharField(max_length=255)
    description = models.TextField()
    ingredients = models.ManyToManyField(Ingredient)  # Relación muchos-a-muchos con Ingredient
    generation_date = models.DateField(auto_now_add=True)
    image = models.URLField(blank=True, null=True)
    cuisine = models.TextField()
    number_of_portions = models.TextField()
    favourite_state = models.BooleanField(default=False)

    def __str__(self):
        return self.title

    def get_absolute_url(self):
        from django.urls import reverse
        return reverse("recipe:show", kwargs={"pk": self.pk})

    @property
    def short_description(self):
        import ast
        description_list = ast.literal_eval(self.description)  
        return ' '.join(description_list)[:150]

``` 
### Beneficios de la Normalización:

**Reducción de Redundancia:**  Al tener una tabla separada para los ingredientes, se evita duplicar la información de ingredientes en múltiples recetas.

**Mantenimiento más Sencillo:** Actualizar la información de un ingrediente no requerirá cambios en múltiples registros de recetas.

**Consultas Más Eficientes:** Se Puede realizar consultas en la base de datos más eficientemente, especialmente cuando se busca recetas basadas en ingredientes.

