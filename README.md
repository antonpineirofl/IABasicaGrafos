# Descrición

Emprega este arquivo para describir os cambios do teu proxecto.

Utiliza o formato en markdown coas marcas básicas que aparcen no seguinte exemplo:

# Título principal
## Subtítulo

Texto normal con **negriña** e *cursiva*.

- Lista 1
- Lista 2

[Ligazón](https://exemplo.com)

# IABasicaGrafos

## Cambio de waypoints

Entré en la escena en **unity**, abrí desde ahí el script *WPManager* y eliminé el nodo entre los waypoints 7 y 3

## Creacion de destino

Abrí el *TanksWaypointsFollow* en **VSCode** y cree un nuevo void llamado gototheotherpoint que me guia al waypoint 6 y creo otro boton en **unity** basado en el boton go to ruin con el texto go to Other

```csharp
using UnityEngine;

public class OlaMundo : MonoBehaviour
{
    void Start()
    {
        Debug.Log("Ola, mundo desde C#!");
    }
}

```