I denne emnet har jeg lært meg hvordan jeg kan samarbeide på samme kode med en gruppe. Vi har jobbet mest med Lego Spike og har programmert på samme robot med mål om å oppnå prosjektet altså den siste oppgaven, oppgave 4. I denne oppgaven har jeg erfart meg med programmering og med å komme med forslag om hvordan vi som en gruppe vi kan forbedre koden. Jeg har lært meg bedre kommunikasjon og har fått mer erfaring innenfor programmering fra gruppemedlemmene mine. 

Vi er ikke ferdig med Oppgave 4 , men vi nærmer seg ferdig. Vi har bare noen utfordringer vi må komme oss gjennom. Her er koden for Oppgave 4:
import motor_pair
import color_sensor
import distance_sensor
from hub import port
import runloop
 
 
 
motor_pair.pair(motor_pair.PAIR_1, port.A, port.B)

GRENSEVERDI = 35
 
 
async def main():
 
    while True:
           
 
        left = color_sensor.reflection(port.D)
        right = color_sensor.reflection(port.C)
 
        if left > GRENSEVERDI and right > GRENSEVERDI:
            motor_pair.move_tank(motor_pair.PAIR_1, -500, -500)
 
        elif left < GRENSEVERDI and right < GRENSEVERDI:
            motor_pair.move_tank(motor_pair.PAIR_1, -450, -450)
            await runloop.sleep_ms(100)
 
        elif left < GRENSEVERDI:
            motor_pair.move_tank(motor_pair.PAIR_1, -500, -50)
 
        elif right < GRENSEVERDI:
            motor_pair.move_tank(motor_pair.PAIR_1, -50, -200)
 
        await runloop.sleep_ms(10)
 
runloop.run(main())


Her er forklaring av koden:
Først så har vi en grenseverdi som er grensen til hva som er svart og hva som er hvit for sensoren. Inne i funksjonen som vi kjører med runloop har vi en while løkke som har en rekke følgene if-kommandoer: Før vi starter med if kommandoene så har vi 2 variabler som skal få en verdi fra 0 til 100 basert 