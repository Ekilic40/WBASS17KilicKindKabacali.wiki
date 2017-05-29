Google Maps Roads API

Diese Api wird verwendet, um zu sehen, wo sich unser Transporter momentan befindet und wie lange er noch zum Zielort braucht. Dazu brauchen wir die Get a Key/Authentication – API, um einen Schlüssel für unseren Standort zu definieren.


Erforderliche Parameter =

path: der zu erstellende Pfad. Für den Parameter "path" ist eine Liste aus Breite-/Länge-Paaren zulässig. Breiten- und Längenwerte sollten durch Kommas getrennt werden. Die Koordinaten sollten durch einen senkrechten Strich (|) getrennt werden. Zum Beispiel: path=60.170880,24.942795|60.170879,24.942796|60.170877,24.942796.

Hinweis: Der Snap-to-Roads-Algorithmus funktioniert am besten, wenn die Punkte nicht zu weit voneinander entfernt liegen. Wenn Sie ungewöhnliches Verhalten bemerken, versuchen Sie, Pfade zu erstellen, deren Punkte näher beieinander liegen. Für optimale Qualität sollten Sie nach Möglichkeit Pfade bereitstellen, auf denen die aufeinanderfolgenden Punktepaare nicht weiter als 300 m auseinander liegen. Auf diese Weise können auch vereinzelte große Lücken zwischen aufeinanderfolgenden Punkten verarbeitet werden, die durch den Verlust des GPS-Signals oder Rauschen entstehen.
key: Der API-Schlüssel Ihrer Anwendung. Ihre Anwendung muss sich jedes Mal, wenn eine Anforderung an die Google Maps Roads API gesendet wird, mithilfe eines API-Schlüssels in der Anforderung identifizieren. So können Sie einen Schlüssel anfordern.

Antworten:
Für jede gültige Anforderung gibt die Google Maps Roads API eine Antwort in dem Format zurück, das in der Anforderungs-URL angegeben ist. Eine Snap to Roads-Antwort kann folgende Elemente aufweisen:

snappedPoints: ein Array mit Snap-Punkten. Jeder Punkt besteht aus folgenden Feldern:
location: enthält einen Wert mit latitude und longitude.
originalIndex: eine Ganzzahl, die den entsprechenden Wert in der ursprünglichen Anforderung angibt. Jeder Wert in der Anforderung sollte einem Snap-to-Roads-Wert in der Antwort zugeordnet sein. Wenn Sie jedoch interpolate=true festgelegt haben, dann enthält die Antwort ggf. mehr Koordinaten als die Anforderung. Interpolierte Werte verfügen nicht über einen originalIndex. Diese Werte werden von 0 an indiziert, ein Punkt mit dem originalIndex 4 ist also der Snap-to-Roads-Wert des 5. Breite-/Länge-Paars, das an den Parameter path übergeben wurde.
placeId: eine eindeutige Kennung für einen Ort. Alle von der Google Maps Roads API zurückgegebenen Orts-IDs entsprechen Straßenabschnitten. [Orts-IDs] können für andere Google APIs verwendet werden, so auch für die Google Places API und die Google Maps JavaScript API. Wenn Sie bspw. Straßennamen für die von der Google Maps Roads API zurückgegebenen Punkte benötigen, übergeben Sie die placeId an die Google Places API oder die Google Maps Geocoding API. Innerhalb der Google Maps Roads API kann die placeId in einer Anforderung für Geschwindigkeitsbegrenzungen übergeben werden, um die Geschwindigkeitsbegrenzung entlang des jeweiligen Straßenabschnitts zu ermitteln.

Die Nutzungsbedienung: https://developers.google.com/maps/documentation/roads/usage-limits?hl=de

