**Comunicazione WiFi tra il Drone e il PC**

Il Parrot Mambo Fly crea una rete WiFi alla quale il PC si connette per stabilire una comunicazione. Una volta connesso, il PC può inviare comandi al drone e ricevere dati dal drone attraverso pacchetti UDP (User Datagram Protocol). Questo protocollo è scelto per la sua bassa latenza, anche se non garantisce la consegna dei pacchetti, che è un compromesso accettabile per il controllo in tempo reale di un drone.

I pacchetti scambiati tra il drone e il PC includono principalmente:

* Comandi di controllo

* Telemetria

* Flusso video

* Feedback e stato

* Configurazioni e aggiornamenti
