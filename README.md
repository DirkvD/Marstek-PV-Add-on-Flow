# Marstek-PV-Add-on-Flow

Node-RED Flow
Stuurt het max laadvermogen van 3 Marstek batterijen (M1/M2/M3) aan via 4 blokken:

Triggers: refresh-knop, elke 5 min, of strategiewijziging.
Reads: strategie, doel-SOC, SOC per batterij, tijdvensters A/B.
Router: kiest strategie:

Timed-Charge: doseert tot doel-SOC aan einde venster. Op doel → 0W. Alle op doel → A/B naar Self-consumption.
Dynamic 2-LOW: doseert tijdens goedkope blokken. LOW voorbij → 2500W. Alle op doel → Self-consumption.
Overige: 2500W (geen sturing).


Safety Guard: bij fase >5000W → -500W per stap (10s wachttijd). <4500W → terug omhoog. Schrijft naar number.marstek_mX_max_charge_power.


Strategie bepaalt gewenst vermogen, Safety Guard beschermt de fases.

Dashboard "Batterij & Zon"
View 1 — Energie Sturing: NoM-balk (import/export), batterij-tegels per fase (SOC + vermogen + fasebelasting met badges OK/Watching/Throttled/Overload), refresh-knop, instellingen voor strategie/doel-SOC/vensters A+B.
View 2 — Frank Energie: prijsgrafieken (all-in, incl. BTW) + zon-forecast combinatie.
Navbar: snelkoppelingen naar overige dashboards.
Dashboard en flow delen dezelfde entities: flow stuurt, dashboard toont en bedient.



Werkend krijgen — wat te doen
1. Importeer de hoofdflow

Node-RED → menu → Import → Marstek_PV_Add-on_Flow.json → Deploy.

2. Plak de "Add to Strategy Dynamic 2" snippet erin

Open je bestaande "Determine dynamic strategy" flow (waar dynamic.data_all wordt opgebouwd).
Importeer Add_to_Strategy_Dynamic_2.json in dezelfde tab.
Verbind de output van je laatste Dynamic-2 node naar de "Store dynamic to flow" change node.
De link out node "Determine dynamic strategy" stuurt automatisch door naar de link in (id 495d15118b9701df) in de Marstek-flow.

3. Controleer Home Assistant entities (allemaal moeten bestaan):

input_select.house_battery_strategy (met opties incl. Timed, Dynamic 2, Self-consumption)
input_select.house_battery_strategy_timed_strat_a / _b (incl. optie Self-consumption)
input_datetime.house_battery_strategy_timed_period_a1/a2/b1/b2
input_number.house_battery_target_soc, _target_m1/m2/m3, _active_window_remaining_minutes, pv_grid_calc_needed_kwh, pv_grid_calc_pv_remaining_usable_kwh
input_text.house_battery_charge_calc_debug, _active_window, _strategy_active_sub_strategy
input_button.house_battery_router_refresh
Sensors: sensor.marstek_m1/m2/m3_battery_state_of_charge, sensor.p1_meter_vermogen_fase_1/2/3, number.marstek_m1/m2/m3_max_charge_power

4. Dashboard

Plak Dashboard.yaml als raw dashboard.
Vereist HACS-cards: button-card, apexcharts-card, navbar-card, card-mod.

5. Test

Druk op refresh-knop op het dashboard → check status onder Router, Safety Guard en Writes nodes (moeten groen/blauw worden, niet rood).
Check input_text.house_battery_charge_calc_debug voor de berekende waarden.
