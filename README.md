; ================================
; Population cap settings
; ================================

#load-if-defined POPULATION-CAP-25
(defconst soldiermin 4)
(defconst soldiermax 9)
(defconst largest 8)
(defconst tiny 1)
(defconst big 10)
(defconst medium 6)
(defconst small 4)
(defconst human 15)
(defconst ATK 10)
#end-if

#load-if-defined POPULATION-CAP-50
(defconst soldiermin 8)
(defconst soldiermax 20)
(defconst largest 18)
(defconst tiny 2)
(defconst big 20)
(defconst medium 11)
(defconst small 6)
(defconst human 25)
(defconst ATK 35)
#end-if

#load-if-defined POPULATION-CAP-75
(defconst soldiermin 16)
(defconst soldiermax 25)
(defconst largest 24)
(defconst tiny 4)
(defconst big 25)
(defconst medium 14)
(defconst small 8)
(defconst human 35)
(defconst ATK 65)
#end-if

#load-if-defined POPULATION-CAP-100
(defconst soldiermin 20)
(defconst soldiermax 34)
(defconst largest 32)
(defconst tiny 6)
(defconst big 30)
(defconst medium 17)
(defconst small 10)
(defconst human 50)
(defconst ATK 80)
#end-if

#load-if-defined POPULATION-CAP-125
(defconst soldiermin 26)
(defconst soldiermax 50)
(defconst largest 48)
(defconst tiny 7)
(defconst big 40)
(defconst medium 20)
(defconst small 12)
(defconst human 70)
(defconst ATK 100)
#end-if

#load-if-defined POPULATION-CAP-150
(defconst soldiermin 45)
(defconst soldiermax 70)
(defconst largest 65)
(defconst tiny 9)
(defconst big 60)
(defconst medium 30)
(defconst small 14)
(defconst human 80)
(defconst ATK 100)
#end-if

#load-if-defined POPULATION-CAP-175
(defconst soldiermin 70)
(defconst soldiermax 95)
(defconst largest 85)
(defconst tiny 11)
(defconst big 80)
(defconst medium 40)
(defconst small 16)
(defconst human 90)
(defconst ATK 150)
#end-if

#load-if-defined POPULATION-CAP-200
(defconst soldiermin 95)
(defconst soldiermax 120)
(defconst largest 105)
(defconst tiny 14)
(defconst big 90)
(defconst medium 45)
(defconst small 18)
(defconst human 70)
(defconst ATK 125)
#end-if

#load-if-defined POPULATION-CAP-225
(defconst soldiermin 110)    ; scaled from 95
(defconst soldiermax 140)    ; scaled from 120
(defconst largest 120)       ; scaled from 105
(defconst tiny 16)           ; scaled from 14
(defconst big 100)           ; scaled from 90
(defconst medium 55)         ; scaled from 45
(defconst small 20)          ; scaled from 18
(defconst human 80)          ; scaled from 70
(defconst ATK 140)           ; scaled from 125
#end-if

#load-if-defined POPULATION-CAP-250
(defconst soldiermin 125)
(defconst soldiermax 160)
(defconst largest 135)
(defconst tiny 18)
(defconst big 110)
(defconst medium 60)
(defconst small 22)
(defconst human 90)
(defconst ATK 155)
#end-if

#load-if-defined POPULATION-CAP-300
(defconst soldiermin 150)
(defconst soldiermax 200)
(defconst largest 165)
(defconst tiny 20)
(defconst big 130)
(defconst medium 80)
(defconst small 25)
(defconst human 110)
(defconst ATK 180)
#end-if

#load-if-defined POPULATION-CAP-400
(defconst soldiermin 200)
(defconst soldiermax 260)
(defconst largest 220)
(defconst tiny 25)
(defconst big 170)
(defconst medium 120)
(defconst small 30)
(defconst human 140)
(defconst ATK 220)
#end-if

#load-if-defined POPULATION-CAP-500
(defconst soldiermin 250)
(defconst soldiermax 320)
(defconst largest 270)
(defconst tiny 30)
(defconst big 210)
(defconst medium 150)
(defconst small 35)
(defconst human 180)
(defconst ATK 260)
#end-if

(defconst water-islands 1001)
; ================================
; Map size settings (corrected)
; ================================

#load-if-defined TINY-MAP
(defrule
(building-type-count-total lumber-camp >= 3)
=>
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-camp-max-distance 15)
(disable-self)
)
#end-if

#load-if-defined SMALL-MAP
(defrule
(building-type-count-total lumber-camp >= 3)
=>
(set-strategic-number sn-placement-zone-size 3)
(set-strategic-number sn-camp-max-distance 20)
(disable-self)
)
#end-if

#load-if-defined MEDIUM-MAP
(defrule
(building-type-count-total lumber-camp >= 3)
=>
(set-strategic-number sn-placement-zone-size 4)
(set-strategic-number sn-camp-max-distance 30)
(disable-self)
)
#end-if

#load-if-defined NORMAL-MAP
(defrule
(building-type-count-total lumber-camp >= 3)
=>
(set-strategic-number sn-placement-zone-size 5)
(set-strategic-number sn-camp-max-distance 40)
(disable-self)
)
#end-if

#load-if-defined LARGE-MAP
(defrule
(building-type-count-total lumber-camp >= 3)
=>
(set-strategic-number sn-placement-zone-size 6)
(set-strategic-number sn-camp-max-distance 50)
(disable-self)
)
#end-if

#load-if-defined GIANT-MAP
(defrule
(building-type-count-total lumber-camp >= 3)
=>
(set-strategic-number sn-placement-zone-size 7)
(set-strategic-number sn-camp-max-distance 60)
(disable-self)
)
#end-if

; ==========================
; Diplomatic stance rule
; ==========================
(defrule
(or (players-stance any-ally neutral)
(players-stance any-ally enemy))
=>
(set-goal this-any-ally 1)
(set-stance this-any-ally enemy))

; ==========================
; Define constants (IDs or numbers only)
; ==========================
(defconst aoE0 42)
(defconst E0a2 36)
(defconst A0e2 18)
(defconst eA0e 331)
(defconst Knight 38)            ; Knight unit ID
(defconst Sp-ear-a 138)            ; Spearman ID
(defconst male-hunter 122)    ; Male villager hunter ID
(defconst female-hunter 216)  ; Female villager hunter ID
(defconst research-pending 2)
(defconst Skirmisher 7)             ; Skirmisher ID
(defconst Man-gonel 130)            ; Mangonel ID
(defconst Milita-a 139)            ; Militia ID
;(defconst battering-ram-line 125)           ; battering-ram-line ID
(defconst y101 879)
(defconst v101 947)
(defconst trian 3)
(defconst off 2)
(defconst on 3)
(defconst boyar 876)          ; Boyar ID
(defconst i 2)
(defconst m 1)
(defconst Polo sn-minimum-water-body-size-for-dock)
(defconst Mon-k 132)      ; Monk ID
;(defconst units 2)
(defconst Arc-her 4)             ; Archer ID
(defconst hand-a 140)            ; hand-cannoneer ID
(defconst cam-a 134)           ; camel-line ID
(defconst cas-a 135)
(defconst castle 82)       ; Castle building ID
(defconst DomreiJak 149)
(defconst Domreipronh 147)
(defconst domrei 150)
(defconst jak 148)
(defconst ram-line 149)
(defconst treb 146)
(defconst chet 145)
(defconst sn-mode-a 144)
(defconst enabled 143)
(defconst fource 142)
(defconst house-a 141)
(defconst sp-att 132)
(defconst unit-a 136)
(defconst buil-d 120)
(defconst hou-se 119)
(defconst timer-triggered 1)
(defconst Bi-gman 118)
(defconst i-n 117)
(defconst df-transit 79)
(defconst sn-current-age 205)
; ==========================
; Gatherer distribution rules
; ==========================

(defrule
(building-type-count-total house > 0)
(current-age < feudal-age) ; Dark Age
=>
(set-strategic-number sn-food-gatherer-percentage 10)
(set-strategic-number sn-wood-gatherer-percentage 10)
(set-strategic-number sn-gold-gatherer-percentage 1)
(set-strategic-number sn-stone-gatherer-percentage 1)
(disable-self))
(defrule
(building-type-count-total mining-camp >= 2)
(current-age < feudal-age) ; Dark Age
=>
(set-strategic-number sn-food-gatherer-percentage 14)
(set-strategic-number sn-wood-gatherer-percentage 12)
(set-strategic-number sn-gold-gatherer-percentage 11)
(set-strategic-number sn-stone-gatherer-percentage 7)
(disable-self))

(defrule
(up-research-status c: feudal-age == research-pending)
=>
(set-strategic-number sn-food-gatherer-percentage 14)
(set-strategic-number sn-wood-gatherer-percentage 12)
(set-strategic-number sn-gold-gatherer-percentage 11)
(set-strategic-number sn-stone-gatherer-percentage 7)
(disable-self)
)

(defrule
(current-age == feudal-age)
=>
(set-strategic-number sn-food-gatherer-percentage 14)
(set-strategic-number sn-wood-gatherer-percentage 12)
(set-strategic-number sn-gold-gatherer-percentage 10)
(set-strategic-number sn-stone-gatherer-percentage 7)
(disable-self))
(defrule
(or(current-age == castle-age)
(up-research-status c: castle-age == research-pending))
(gold-amount >= 800)
(building-type-count-total castle > 0)
=>
(set-strategic-number sn-food-gatherer-percentage 14)
(set-strategic-number sn-wood-gatherer-percentage 4)
(set-strategic-number sn-gold-gatherer-percentage 14)
(set-strategic-number sn-stone-gatherer-percentage 0)
(disable-self))
(defrule
(current-age >= imperial-age)
=>
(set-strategic-number sn-food-gatherer-percentage 30)
(set-strategic-number sn-wood-gatherer-percentage 12)
(set-strategic-number sn-gold-gatherer-percentage 11)
(set-strategic-number sn-stone-gatherer-percentage 4)
)

; =========================================================
; === HOLD ALL MILITARY INSIDE TOWN UNTIL POP = 200    ===
; ===  (NO sn-attack-now USED)                         ===
; =========================================================

; ---------- CONSTANTS ----------
(defconst MIL_ATTACK_THRESHOLD           220)   ; start releasing army at this pop
(defconst MAX_TOWN_RADIUS                20)   ; overall size of your town area
(defconst DEFENSE_DISTANCE_BEFORE_ATTACK   6)   ; max tiles soldiers can move from town
(defconst DEFENSE_DISTANCE_AFTER_ATTACK   50)   ; normal defense radius after release
(defconst ATTACK_GROUP_SIZE_AFTER        40)    ; optional, for larger post-release groups

; ---------- INITIAL SETUP ----------
(defrule
(true)
=>
(set-strategic-number sn-maximum-town-size        MAX_TOWN_RADIUS)
(set-strategic-number sn-defense-distance         DEFENSE_DISTANCE_BEFORE_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers  0) ; 0 = keep all soldiers idle/grouped
(chat-local-to-self "TOWN_RADIUS 20")
(disable-self)
)

; ---------- KEEP ARMY INSIDE TOWN UNTIL READY ----------
(defrule
(military-population < MIL_ATTACK_THRESHOLD)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_BEFORE_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 0)   ; don’t auto-task soldiers
)

; ---------- RELEASE ARMY WHEN THRESHOLD REACHED ----------
(defrule
(military-population >= MIL_ATTACK_THRESHOLD)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
)
(defrule
(military-population >= 20)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 25)
(chat-local-to-self "TOWN_RADIUS 25")
(set-goal ATK on)
(disable-self)
)

(defrule
(military-population >= 30)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 30)
(chat-local-to-self "TOWN_RADIUS 30")
(set-goal ATK on)
(disable-self)
)
(defrule
(military-population >= 50)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 35)
(chat-local-to-self "TOWN_RADIUS 35")
(set-goal ATK on)
(disable-self)
)
(defrule
(military-population >= 60)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 60)
(chat-local-to-self "TOWN_RADIUS 60")
(set-goal buil-d hou-se)
(set-goal ATK on)
(disable-self)
)
(defrule
(military-population >= 100)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 80)
(chat-local-to-self "TOWN_RADIUS 80")
(set-goal ATK on)
(disable-self)
)
(defrule
(military-population >= 200)
(building-type-count-total wonder == 0)
=>
(set-strategic-number sn-maximum-town-size 120)
(set-strategic-number sn-defense-distance 120)
(set-strategic-number sn-task-ungrouped-soldiers 0)
(set-strategic-number sn-minimum-water-body-size-for-dock 4000)
(chat-local-to-self "MacoMap ATK")
(set-goal ATK on)
)
(defrule
(military-population >= 320)
(building-type-count-total wonder == 0)
=>
(set-strategic-number sn-maximum-town-size 220)
(set-strategic-number sn-defense-distance 220)
(set-strategic-number sn-task-ungrouped-soldiers 0)
(set-strategic-number sn-minimum-water-body-size-for-dock 4000)
(chat-local-to-self "MacoMap ATK")
(set-goal ATK on)
)
(defrule
(military-population >= ATK)
(building-type-count-total wonder == 0)
=>
(set-strategic-number sn-maximum-town-size 254)
(set-strategic-number sn-defense-distance 254)
(set-strategic-number sn-task-ungrouped-soldiers 0)
(set-strategic-number sn-minimum-water-body-size-for-dock 4000)
(chat-local-to-self "MacoMap ATK")
(set-goal ATK on)
)
(defrule
(goal ATK on)
(players-military-population any-enemy < 50)
=>
(set-goal ATK off)
)
(defrule
(goal ATK off)
;(military-population >= ATK)
(players-military-population any-enemy > 50)
(building-type-count-total wonder == 0)
=>
(set-strategic-number sn-maximum-town-size 15)
(set-strategic-number sn-defense-distance         DEFENSE_DISTANCE_BEFORE_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers  0) ; 0 = keep all soldiers idle/grouped
(set-strategic-number sn-minimum-water-body-size-for-dock 999)
(chat-local-to-self "MacoMap Retreat!!!")
)
(defrule
(strategic-number sn-maximum-town-size >= 40)
(strategic-number sn-maximum-town-size < 254)
(or
(unit-type-count battering-ram-line > 0)
(unit-type-count trebuchet-set > 0)
)
(up-building-type-in-town c: town-center == 0)
(up-building-type-in-town c: castle == 0)
(up-building-type-in-town c: watch-tower == 0)
(up-building-type-in-town c: bombard-tower == 0)
=>
(up-modify-sn sn-maximum-town-size c:+ 5)
(up-modify-sn sn-safe-town-size s:= sn-maximum-town-size)
(up-set-defense-priority c: town-center c: 20000)
(up-set-defense-priority c: castle c: 30000)
(set-strategic-number sn-disable-defend-groups 1)
)

(defrule
(military-population < 20)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 15)
(chat-local-to-self "retreat RADIUS 15")
(up-retreat-to castle c: knight-line)
(up-retreat-to castle c: militiaman-line)
(up-retreat-to castle c: skirmisher-line)
(up-retreat-to castle c: spearman-line)
(disable-self)
)

(defrule
(military-population < 30)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 15)
(chat-local-to-self "retreat RADIUS 15")
(up-retreat-to castle c: knight-line)
(up-retreat-to castle c: militiaman-line)
(up-retreat-to castle c: skirmisher-line)
(up-retreat-to castle c: spearman-line)
(disable-self)
)
(defrule
(military-population < 50)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 15)
(chat-local-to-self "retreat RADIUS 15")
(up-retreat-to castle c: knight-line)
(up-retreat-to castle c: militiaman-line)
(up-retreat-to castle c: skirmisher-line)
(up-retreat-to castle c: spearman-line)
(disable-self)
)
(defrule
(military-population < 60)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 15)
(chat-local-to-self "retreat RADIUS 15")
(up-retreat-to castle c: knight-line)
(up-retreat-to castle c: militiaman-line)
(up-retreat-to castle c: skirmisher-line)
(up-retreat-to castle c: spearman-line)
(disable-self)
)
(defrule
(military-population >= 100)
=>
(set-strategic-number sn-defense-distance DEFENSE_DISTANCE_AFTER_ATTACK)
(set-strategic-number sn-task-ungrouped-soldiers 1)   ; allow soldiers to auto-task/attack
(set-strategic-number sn-maximum-town-size 30)
(chat-local-to-self "TOWN_RADIUS 30")
(disable-self)
)
; ================================
; AI initialization rule
; ================================
(defconst place-control 2)
(defconst temp-goal5 54)
(defconst housing-goal 21)
(defconst increase-town-size-goal 1)
(defrule
(true)
=>
(up-set-defense-priority c: house c: 1)
(up-set-defense-priority c: watch-tower c: 500); default = 2000, 500 = standard military buildings
(up-set-defense-priority c: guard-tower c: 500)
(up-set-defense-priority c: keep c: 500)
(up-set-defense-priority c: bombard-tower c: 500)
(up-set-defense-priority c: town-center c: 900)
(up-set-defense-priority c: market c: 700)
(up-set-defense-priority c: monastery c: 750)
(up-set-defense-priority c: mining-camp c: 1000)
(up-set-defense-priority c: lumber-camp c: 1000)
(up-set-defense-priority c: barracks c: 100)
(up-set-defense-priority c: archery-range c: 100)
(up-set-defense-priority c: stable c: 100)
(up-set-defense-priority c: siege-workshop c: 500)
(disable-self)
)
(defrule
(true)
=>
(set-goal temp-goal5 0)
(set-strategic-number sn-current-age df-transit)
(up-get-fact unit-type-count villager-builder temp-goal5); Don't start more buildings than we have villagers that can build or we mess up. This idea is taken from Barbie.
(set-strategic-number sn-placement-fail-delta 0)
(set-strategic-number sn-placement-zone-size 5)
)

(defrule
(game-time < 1)
=>
(set-strategic-number sn-minimum-civilian-explorers 1)     ; 1 explorer (default)
(set-strategic-number sn-cap-civilian-explorers 1)         ; cap 2 max explorers
(set-strategic-number sn-number-explore-groups 1)          ; 2 groups, not 4
(set-strategic-number sn-cap-civilian-builders 0)			; max 20 builders
(set-strategic-number sn-percent-civilian-builders 1)	    ;build 100%
(set-goal fource house-a)
(disable-self)
)
(defrule
(goal fource house-a)
(game-time < 10)
=>
(set-strategic-number sn-minimum-civilian-explorers 0)     ; 1 explorer (default)
(set-strategic-number sn-cap-civilian-explorers 0)         ; cap 2 max explorers
(set-strategic-number sn-cap-civilian-builders 100)			; max 20 builders
(set-strategic-number sn-percent-civilian-builders 100)	    ;build 100%
(set-goal sn-mode-a enabled)
(disable-self)
)
(defrule
(game-time > 10)
(goal sn-mode-a enabled)
(building-type-count-total house == 1)
=>
; Hunting & food
(set-strategic-number sn-maximum-hunt-drop-distance 20)
(set-strategic-number sn-minimum-boar-hunt-group-size 2)   ; 2 villagers for boar
(set-strategic-number sn-maximum-food-drop-distance 16)
(set-strategic-number sn-mill-max-distance 16)

; Exploration
(set-strategic-number sn-minimum-civilian-explorers 0)     ; 1 explorer (default)
(set-strategic-number sn-cap-civilian-explorers 0)         ; cap 2 max explorers
;(set-strategic-number sn-number-explore-groups 2)          ; 2 groups, not 4

; Civilian settings
(set-strategic-number sn-cap-civilian-gatherers 200)       ; allow gatherers
(set-strategic-number sn-cap-civilian-builders 20)			; max 20 builders
(set-strategic-number sn-percent-civilian-builders 100)	    ;build 100%
(set-strategic-number sn-allow-civilian-defense 1)         ; defend if attacked
(set-strategic-number sn-required-forest-tiles 90)         ; forest size check

; Training
(set-strategic-number sn-enable-training-queue 1)
(disable-self)
)
(defrule
(true)
=>
(set-strategic-number sn-minimum-water-body-size-for-dock 999); don't build docks in small puddles
(set-strategic-number sn-minimum-attack-group-size 1)
(set-strategic-number sn-zero-priority-distance 480)
(set-strategic-number sn-attack-group-gather-spacing 5)
(set-strategic-number sn-do-not-scale-for-difficulty-level 1)
(set-strategic-number sn-initial-exploration-required 0)
(set-strategic-number sn-gather-defense-units 1)
(set-strategic-number sn-ignore-tower-elevation 1)
(set-strategic-number sn-task-ungrouped-soldiers 0)
(set-strategic-number sn-forage-defend-priority 1)
(set-strategic-number sn-gold-defend-priority 1)
(set-strategic-number sn-stone-defend-priority 1)
(set-strategic-number sn-livestock-defend-priority 1)
(generate-random-number 100)
(disable-self))

(defrule
(true)
=>
(up-add-research-cost c: -1 c: -1)
; === Make all Age advancements free ===
(up-add-research-cost dark-age c: -1 -1)
(up-add-research-cost feudal-age c: -1 -1)
(up-add-research-cost castle-age c: -1 -1)
(up-add-research-cost imperial-age c: -1 -1)

; === Economy upgrades free ===
(up-add-research-cost ri-loom c: -1 -1)
(up-add-research-cost ri-wheel-barrow c: -1 -1)
(up-add-research-cost ri-hand-cart c: -1 -1)
(up-add-research-cost ri-double-bit-axe c: -1 -1)
(up-add-research-cost ri-bow-saw c: -1 -1)
(up-add-research-cost ri-two-man-saw c: -1 -1)
(up-add-research-cost ri-horse-collar c: -1 -1)
(up-add-research-cost ri-heavy-plow c: -1 -1)
(up-add-research-cost ri-crop-rotation c: -1 -1)
(up-add-research-cost ri-gold-mining c: -1 -1)
(up-add-research-cost ri-gold-shaft-mining c: -1 -1)
(up-add-research-cost ri-stone-mining c: -1 -1)
(up-add-research-cost ri-stone-shaft-mining c: -1 -1)

; === Military upgrades free ===
(up-add-research-cost ri-fletching c: -1 -1)
(up-add-research-cost ri-bodkin-arrow c: -1 -1)
(up-add-research-cost ri-bracer c: -1 -1)
(up-add-research-cost ri-ballistics c: -1 -1)
(up-add-research-cost ri-thumb-ring c: -1 -1)
(up-add-research-cost ri-chemistry c: -1 -1)

(up-add-research-cost ri-squires c: -1 -1)
(up-add-research-cost ri-arson c: -1 -1)
(up-add-research-cost ri-supplies c: -1 -1)
(up-add-research-cost ri-champion c: -1 -1)

(up-add-research-cost ri-bloodlines c: -1 -1)
(up-add-research-cost ri-husbandry c: -1 -1)
(up-add-research-cost ri-paladin c: -1 -1)
)
(defrule
(true)
=>
; === Siege + University ===
(up-add-research-cost ri-siege-engineers c: -1 -1)
(up-add-research-cost ri-masonry c: -1 -1)
(up-add-research-cost ri-architecture c: -1 -1)
(up-add-research-cost ri-fortified-wall c: -1 -1)
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
)

; === Remove all resource costs for AI actions ===

; === Zero Cost Initialization Rule ===
(defrule
(true)
(can-research-with-escrow feudal-age)
=>
(research feudal-age)
)

(defrule
(true)
(can-research-with-escrow castle-age)
=>
(research castle-age)
)

(defrule
(true)
(can-research-with-escrow imperial-age)
=>
(research imperial-age)
)

; ================================
; Dark Age – Build Houses
; ================================
#load-if-defined POST-IMPERIAL-AGE-START
(defconst pop-house 20)
#else
(defconst pop-house 50)
#end-if
(defrule
(building-type-count-total town-center > 0)
(or 	(housing-headroom < 3); too late actually, but if we have no food we can't train vils anyways.
(and	(population > 10)
(housing-headroom < 4)))
(population-headroom > 0)
(up-pending-objects c: house < 2)
=>
(set-goal housing-goal 1)
(set-strategic-number sn-maximum-town-size 60))


(defrule
(or(current-age == dark-age)
(current-age == feudal-age))
(housing-headroom < 3)
(population-headroom > 2)
(up-pending-objects c: house < 2)
(can-build house)
=>
(up-set-placement-data my-player-number -1 c: 16)
(set-strategic-number sn-placement-zone-size 13)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: house)
(build house)
(set-goal sn-mode-a enabled)
(set-goal housing-goal 0)
(up-modify-goal temp-goal5 c:+ 1)
)
(defrule
(current-age == dark-age)
(housing-headroom < 3)
(population-headroom > 2)
(can-build house)
=>
(up-set-placement-data my-player-number -1 c: 16)
(set-strategic-number sn-placement-zone-size 13)
(set-strategic-number sn-placement-fail-delta 0)
;(up-build place-control 0 c: house)
;(build house)
;(set-goal housing-goal 0)
(up-modify-goal temp-goal5 c:+ 1)
)

; ================================
; Dark Age – Build Mill (if food resource found)
; ================================
(defrule
(or(and(current-age == dark-age)
(current-age == feudal-age))
(building-type-count-total mill < 1))
(or(and(current-age == castle-age)
(current-age == imperial-age))
(building-type-count-total mill < 2))
(resource-found food)
(building-type-count-total house >= 1)
(can-build mill)
=>
(build mill)
)
(defrule
(current-age < feudal-age)
(building-type-count-total mill >= 1)
(building-type-count-total lumber-camp >= 1)
(building-type-count-total mining-camp < 2)
(can-build mining-camp)
=>
(build mining-camp)
(disable-self)
)
(defrule
(current-age < feudal-age)
(building-type-count-total mining-camp >= 1)
(building-type-count-total mining-camp < 2)
(resource-found stone)
(can-build mining-camp)
=>
(build mining-camp)
(disable-self)
)
; ================================
; Dark Age – Build Lumber Camp
; ================================
(defrule
(current-age < feudal-age)
(building-type-count-total mill >= 1)
(building-type-count-total house >= 2)
(can-build lumber-camp)
=>
(build lumber-camp)
(disable-self)
)

; ================================
; Dark Age – Train Villagers until 15
; ================================
(defrule
(current-age < feudal-age)
(unit-type-count-total villager < 24)
(can-train villager)
=>
(train villager)
)
(defrule
(current-age < feudal-age)
(food-amount >= 550)
(unit-type-count-total villager < 25)
(can-train villager)
=>
(train villager)
)
(defrule
(or(or(or(or(or(current-age == dark-age)
(current-age == feudal-age))
(current-age == castle-age))
(up-research-status c: feudal-age == research-pending))
(up-research-status c: castle-age == research-pending))
(up-research-status c: imperial-age == research-pending))
(building-type-count-total mining-camp >= 2)
(unit-type-count-total villager >= 15)
(building-type-count-total farm < 8)
(can-build farm)
=>
(build farm)
)
(defrule
(or
(current-age == castle-age)
(up-research-status c: castle-age == research-pending))
(building-type-count-total mining-camp >= 2)
(unit-type-count-total villager >= 15)
(building-type-count-total farm < 14)
(can-build farm)
=>
(build farm))
(defrule
(not (civ-selected khmer))
(current-age == feudal-age)
(building-type-count-total mill >= 1)
(building-type-count-total lumber-camp >= 1)
(building-type-count-total market < 1)
(can-build market)
=>
(build market)
)
(defrule
(or(or(not (civ-selected khmer))
(current-age == feudal-age))
(up-research-status c: imperial-age == research-pending))
(wood-amount > 250)
(building-type-count-total mill >= 1)
(or(building-type-count-total lumber-camp >= 1)
(building-type-count-total mule-cart >= 1))
(building-type-count-total market < 1)
(can-build market)
=>
(build market)
)
(defrule
(not (civ-selected khmer))
(or(current-age == feudal-age)
(current-age == dark-age))
(building-type-count-total mule-cart < 4)
(can-build mule-cart)
=>
(build mule-cart)
)
(defrule
(not (civ-selected khmer))
(or(current-age == dark-age)
(up-research-status c: feudal-age == research-pending))
(building-type-count-total mill >= 1)
(or(building-type-count-total lumber-camp >= 1)
(building-type-count-total mule-cart >= 1))
(building-type-count-total barracks < 1)
(can-build barracks)
=>
(build barracks)
)
(defrule
(or(or(not (civ-selected khmer))
(current-age == feudal-age))
(up-research-status c: imperial-age == research-pending))
(wood-amount > 250)
(building-type-count-total mill >= 1)
(building-type-count-total lumber-camp >= 1)
(building-type-count-total barracks < 1)
(can-build barracks)
=>
(build barracks)
)
(defrule
(not (civ-selected khmer))
(current-age == feudal-age)
=>
(set-strategic-number sn-food-gatherer-percentage 10)
(set-strategic-number sn-wood-gatherer-percentage 15)
(set-strategic-number sn-gold-gatherer-percentage 4)
(set-strategic-number sn-stone-gatherer-percentage 3)
(disable-self)
)
(defrule
(not (civ-selected khmer))
(current-age == feudal-age)
(building-type-count-total blacksmith == 1)
(building-type-count-total archery-range == 1)
(building-type-count-total stable == 1)
(building-type-count-total barracks == 1)
=>
(set-strategic-number sn-food-gatherer-percentage 15)
(set-strategic-number sn-wood-gatherer-percentage 10)
(set-strategic-number sn-gold-gatherer-percentage 4)
(set-strategic-number sn-stone-gatherer-percentage 3)
(disable-self)
)
(defrule
(or(not (civ-selected khmer))
(current-age == feudal-age))
(wood-amount > 250)
(building-type-count-total mill >= 1)
(building-type-count-total lumber-camp >= 1)
(building-type-count-total blacksmith < 1)
(can-build blacksmith)
=>
(build blacksmith)
)
(defrule
(or(or(not (civ-selected khmer))
(current-age == feudal-age))
(up-research-status c: imperial-age == research-pending))
(wood-amount > 250)
(building-type-count-total mill >= 1)
(building-type-count-total lumber-camp >= 1)
(building-type-count-total archery-range < 1)
(can-build archery-range)
=>
(build archery-range)
)
(defrule
(or(or(not (civ-selected khmer))
(current-age == feudal-age))
(up-research-status c: imperial-age == research-pending))
(wood-amount > 250)
(building-type-count-total mill >= 1)
(building-type-count-total lumber-camp >= 1)
(building-type-count-total stable < 1)
(can-build stable)
=>
(build stable)
)
(defrule
(not (civ-selected khmer))
(current-age == castle-age)
(building-type-count-total mill >= 1)
(building-type-count-total lumber-camp >= 1)
(building-type-count-total university < 1)
(can-build university)
=>
(build university)
)
(defrule
(not (civ-selected khmer))
(current-age == feudal-age)
=>
(research ri-loom))
; ================================
; Research Feudal Age (once requirements met)
; ================================
(defrule
(true)
(can-research feudal-age)
=>
(chat-to-all "Advancing to Feudal Age")
(research feudal-age))

(defrule
(up-research-status c: feudal-age == research-pending)
(building-type-count-total mining-camp < 2)
(can-build mining-camp)
=>
(build mining-camp)
(disable-self)
)

;------------------------------------------------------------------------
; Dark Age: build 1 lumber camp once and set 3 villagers to wood

(defrule
(current-age == feudal-age)
(building-type-count-total mining-camp < 1)
(resource-found gold)
(can-build mining-camp)
=>
(build mining-camp)
)
(defrule
(current-age == feudal-age)
(unit-type-count-total villager < 25)
(can-train villager)
=>
(train villager)
)
; ================================
; Feudal Age – Build Barracks
; ================================
(defrule
(current-age == feudal-age)
(up-research-status c: castle-age == research-pending)
(building-type-count-total stable < 1)
(can-build stable)
=>
(up-set-placement-data my-player-number -1 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: stable)
(build stable)
)

(defrule
(current-age == feudal-age)
(town-under-attack)
(unit-type-count-total scout-cavalry < 10)
=>
(train scout-cavalry)
)
(defrule
(true)
(can-research castle-age)
=>
(research castle-age))
;; =========================
;; Feudal Age Military AI
;; =========================

;; Check if we are in Feudal Age
(defrule
(or(current-age == castle-age)
(up-research-status c: castle-age == research-pending))
(unit-type-count-total militia < 5)
(food-amount >= 1058)
(gold-amount >= 858)
(can-train militia)
=>
(train militia)) ;; train 3 militia

;----------------------------------------------------------------------------------------------

(defrule
(current-age == castle-age)
(unit-type-count-total villager < 34)
(can-train villager)
=>
(train villager)
)

; ================================
; Build extra Town Centers after Market exists
; ================================
(defrule
(up-research-status c: castle-age == research-pending)
(resource-found gold)
(building-type-count-total mining-camp < 2)
(can-build mining-camp)
=>
(build mining-camp)
)
;------------------------------------------------------------------------
; Dark Age: build 1 lumber camp once and set 3 villagers to wood

(defrule
(current-age == castle-age)
(building-type-count-total mining-camp < 2)
(resource-found gold)
(can-build mining-camp)
=>
(build mining-camp)
)

(defrule
(unit-type-count-total villager >= 35)
(or(current-age == castle-age)
(current-age == imperial-age))
(or(and(building-type-count-total farm < 32)
(current-age == imperial-age))
(building-type-count-total farm < 52))
(building-type-count-total town-center >= 2)
(building-type-count-total monastery >= 1)
(can-build farm)
=>
(build farm)
)
(defrule
(current-age == feudal-age)
(or(current-age == castle-age)
(up-research-status c: castle-age == research-pending))
(building-type-count-total farm < 10)
(can-build farm)
=>
(build farm)
)
(defrule
(current-age == castle-age)
(building-type-count-total town-center < 2)
(can-build town-center)
(resource-found wood)
=>
(build town-center)
)
(defrule
(or(current-age == imperial-age)
(up-research-status c: imperial-age == research-pending))
(building-type-count-total town-center < 3)
(resource-found wood)
(can-build town-center)
=>
(build town-center))
(defrule
(current-age == castle-age)
(building-type-count-total castle < 1)
(can-build castle)
=>
(build castle)
(up-set-placement-data my-player-number -1 c: 16)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: castle)
(up-jump-rule 2)
)
(defrule
(current-age == castle-age)
(resource-found food)
(building-type-count-total farm >= 30)
(building-type-count-total town-center >= 3)
(building-type-count-total mill < 2)
(can-build mill)
=>
(build mill)
(disable-self)
)

(defrule
(true)
(can-research imperial-age)
=>
(research imperial-age))

(defrule
(up-research-status c: imperial-age == research-pending)
(building-type-count-total monastery < 1)
(can-build monastery)
=>
(build monastery))

(defrule
(current-age == castle-age)
(food-amount >= 1050)
(or(gold-amount < 1050)
(up-research-status c: imperial-age == research-pending))
(unit-type-count-total spearman < 10)
(can-train spearman)
=>
(train spearman)) ;; train 5 spearmen

(defrule
(current-age == castle-age)
(up-research-status c: imperial-age == research-pending)
=>
(set-strategic-number sn-cap-civilian-builders 20))
(defrule
(current-age == castle-age)
(up-research-status c: imperial-age == research-pending)
(building-type-count-total blacksmith < 1)
(can-build blacksmith)
=>
(build blacksmith))
(defrule
(current-age == castle-age)
(unit-type-count-total monk < 2)
(gold-amount >= 1000)
=>(
    train monk))
    ;-----------------------------------------------------------------------------------
    (defrule
    (current-age == imperial-age)
    (unit-type-count-total villager < 70)
    (can-train villager)
    =>
    (train villager)
)
(defrule
(military-population > 40)
(unit-type-count-total villager < 100)
(can-train villager)
=>
(train villager)
)
(defrule
(current-age == castle-age)
(up-research-status c: imperial-age == research-pending)
(unit-type-count-total villager < 50)
(can-train villager)
=>
(train villager))
(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(building-type-count-total market < 1)
(can-build market)
=>
(up-set-placement-data my-player-number -1 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: market)
(build market)
)
(defrule
(up-research-status c: imperial-age == research-pending)
(resource-found gold)
(building-type-count-total mining-camp < 2)
(can-build mining-camp)
=>
(build mining-camp)
)
(defrule
(current-age == castle-age)
(building-type-count-total town-center >= 2)
(building-type-count-total monastery < 1)
=>
(build monastery))

;------------------------------------------------------------------------
; Dark Age: build 1 lumber camp once and set 3 villagers to wood

(defrule
(current-age == imperial-age)
(building-type-count-total mining-camp < 4)
(resource-found gold)
(can-build mining-camp)
=>
(build mining-camp)
)
; House building
; ================================

(defrule
;   (goal housing-goal 1)
(or(current-age >= imperial-age)
(current-age >= castle-age))
;  (housing-headroom < 50)
;   (population-headroom > 0)
;   (up-pending-objects c: house < 5)
=>
;   (up-set-placement-data my-player-number 909 c: -1)
;	(up-build 5 0 c: house)

;	(set-goal housing-goal 1)
(up-modify-goal temp-goal5 c:+ 1)
)

(defrule
(goal housing-goal 1)
(or	(up-pending-objects c: house < 1)
(or	(and	(and	(population >= 90)
(housing-headroom < 6))
(or	(up-pending-objects c: house < 2)
(population >= pop-house)))
(and	(game-time < 30)
(and	(wood-amount >= 225)
(and	(population >= 10)
(housing-headroom <= 0))))))
(up-pending-objects c: house < 3)
(can-build house)
=>
(up-set-placement-data my-player-number 909 c: -1)
(up-build 5 0 c: house)
(chat-local-to-self "CHECK HOUSE")
(set-goal housing-goal 0)
(set-goal increase-town-size-goal house))
; ================================

; ================================
; Build up to 4 Castles in Imperial Age
; ================================
(defrule
(current-age == imperial-age)
;(building-type-count-total castle < 3)
(can-build castle)
=>
(up-set-placement-data my-player-number -1 c: 16)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: castle)
(up-jump-rule 2)
(build castle)
)
(defrule
(current-age >= imperial-age)
(building-type-count-total castle > 0)  ; Castle exists
(unit-type-count-total ballista-elephant-line < 10)
(can-train ballista-elephant-line)                     ; Ballista Elephant ID
=>
(train ballista-elephant-line))
(defrule
(up-pending-objects c: town-center >= 2)
(building-type-count-total castle < 1)
(can-build castle)
=>
(build castle))

(defrule
(current-age == imperial-age)
(building-type-count-total blacksmith < 1)
=>
(up-set-placement-data my-player-number -1 c: 16)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: blacksmith)
(build blacksmith))

; --- Imperial Age military buildings ---
(defrule
(or(or(current-age == feudal-age)
(current-age == castle-age))
(up-research-status c: castle-age == research-pending))
(building-type-count-total stable >= 2)
(building-type-count-total barracks < 4)
(up-pending-objects c: barracks < 3)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: barracks)
(build barracks))
(defrule
(current-age == castle-age)
(building-type-count-total monastery >= 1)
(building-type-count-total stable < 2)
(up-pending-objects c: stable < 2)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: stable)
(build stable))
(defrule
(or(or(current-age == feudal-age)
(current-age == castle-age))
(up-research-status c: castle-age == research-pending))
(building-type-count-total stable < 4)
(up-pending-objects c: stable < 4)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: stable)
(build stable))
(defrule
(or(or(current-age == feudal-age)
(current-age == castle-age))
(up-research-status c: castle-age == research-pending))
(building-type-count-total stable >= 2)
(building-type-count-total archery-range < 4)
(up-pending-objects c: archery-range < 4)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: archery-range)
(build archery-range))
(defrule
(current-age == imperial-age)
(building-type-count-total town-center >= 3)
(building-type-count-total monastery < 1)
=>
(build monastery))

(defrule
(current-age >= imperial-age)
(building-type-count-total town-center >= 3)
(research-completed ri-illumination)
(building-type-count-total monastery < 1)
=>
(build monastery))
(defrule
(current-age >= imperial-age)
(population >= 100)
(building-type-count-total siege-workshop < 1)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: siege-workshop)
(build siege-workshop))

(defrule
(current-age >= imperial-age)
(building-type-count-total town-center >= 3)
(building-type-count-total house >= 30)
;(wood-amount > 500)
(resource-found wood)
(can-build lumber-camp)
=>
(build lumber-camp)
)
(defrule
(current-age >= imperial-age)
(building-type-count-total house >= 30)
;(wood-amount > 500)
(resource-found gold)
(can-build mining-camp)
=>
(build mining-camp)
)

(defrule
(goal domrei jak)
(current-age == imperial-age)
(wood-amount > 1000)
(unit-type-count-total skirmisher-line < 60)
(can-train skirmisher-line)
=>
(train skirmisher-line))
(defrule
(current-age == imperial-age)
=>
(set-strategic-number sn-cap-civilian-builders 20)

(disable-self))
;----------------------------------------------------------------------

; ================================
; Boar hunting setup
; ================================
(defrule
(or (unit-type-count-total villager >= 18) (sheep-and-forage-too-far))
(dropsite-min-distance boar-hunting > 0)
(strategic-number sn-enable-boar-hunting != 2)
(unit-type-count female-hunter == 0)
(unit-type-count male-hunter == 0)
=>
(set-strategic-number sn-enable-boar-hunting 2)
(set-strategic-number sn-minimum-boar-lure-group-size 0)
(set-strategic-number sn-minimum-boar-hunt-group-size 0)
)

(defrule
(unit-type-count female-hunter == 0)
(unit-type-count male-hunter == 0)
(unit-type-count-total villager >= 18)
(strategic-number sn-enable-boar-hunting == 2)
=>
(set-strategic-number sn-minimum-boar-lure-group-size 0)
(set-strategic-number sn-minimum-boar-hunt-group-size 0)
(set-strategic-number sn-minimum-number-hunters 4)
(disable-self)
)

; ================================

; ================================
; Mining camps
; ================================
(defrule
(current-age == imperial-age)
(dropsite-min-distance gold > 3)
;(unit-type-count-total villager >= 60)
(building-type-count-total house >= 60)
(resource-found gold)
(can-build mining-camp)
=>
(build mining-camp)
(disable-timer 2)
(enable-timer 2 220))

(defrule
(current-age == imperial-age)
;(unit-type-count-total villager >= 60)
(or (resource-found gold) (resource-found stone))
(building-type-count-total mining-camp < 4)
(can-build mining-camp)
=>
(build mining-camp))

; ================================
; Economy balancing
; ================================

;-----------------------------------------------------------

(defrule
(current-age >= imperial-age)
(building-type-count-total town-center >= 3)
(building-type-count-total dock < 3)
(can-build dock)
=>
(build dock)
)

(defrule
(building-type-count-total castle < 1)
=>
(up-modify-goal 94 s:= 243)
(up-modify-goal 94 c:- 50)
(up-modify-goal 94 c:min 1)
(up-modify-goal 94 c:max -1)
(up-modify-goal 94 c:* -1)
;(up-modify-sn sn-placement-fail-delta g:= 94)
; (up-modify-goal 94 s:* sn-maximum-town-size)
(up-modify-goal 94 c:min 30)
(up-modify-goal 94 c:max -3)
)

(defrule
(not (town-under-attack))
(population >= 200)
(building-type-count-total wonder < 1)
(game-time > 1800)
=>
(build wonder)
)

(defrule
(up-enemy-units-in-town < 10)
(building-type-count-total wonder >= 1)
=>
(up-retreat-to wonder c: -1)
(disable-self)
)

(defrule
(players-building-type-count any-enemy castle > 0)
(unit-type-count-total trebuchet < 2)
=>
(up-retreat-to castle c: knight-line)
(up-retreat-to castle c: militiaman-line)
(up-retreat-to castle c: skirmisher-line)
(up-retreat-to castle c: spearman-line)
(disable-self))
(defrule
(unit-type-count-total trebuchet < 2)
(military-population < 200)
=>
(up-retreat-to castle c: knight-line)
(up-retreat-to castle c: militiaman-line)
(up-retreat-to castle c: skirmisher-line)
(up-retreat-to castle c: spearman-line)
(set-goal treb chet)
(disable-self))
(defconst treb 146)
(defconst chet 145)
(defrule
(goal treb chet)
(unit-type-count-total trebuchet < 4)
(can-train trebuchet)
=>
(train trebuchet)
)
(defrule
;(game-time > 720)
(wood-amount > 1000)
(gold-amount < 1000)
(or
(commodity-selling-price wood >= 50)
(military-population < soldiermin)
)
=>
(sell-commodity wood)
)
(defrule
;(game-time > 720)
(current-age == imperial-age)
(food-amount < 500)
(gold-amount > 450)
(commodity-buying-price food >= 150)

=>
(buy-commodity food)
)
(defrule
(current-age == imperial-age)
;(game-time > 720)
(stone-amount < 650)
(gold-amount > 450)
(commodity-buying-price stone >= 150)

=>
(buy-commodity stone)
)
(defrule
(game-time > 720)
(wood-amount > 1100)
(gold-amount < 1100)
(or
(commodity-selling-price wood >= 50)
(military-population < largest)
)
=>
(sell-commodity wood)
)

(defrule
(building-type-count-total town-center >= 3)
(wood-amount > 1100)
(gold-amount < 1100)
(or
(commodity-selling-price wood >= 50)
(military-population < medium)
)
=>
(sell-commodity wood)
)

(defconst elite-magyar-huszar 871)
(defconst magyar-huszar 869)
(defconst ri-elite-magyar-huszar 472)
(defconst boyar 876)
(defconst ri-elite-boyar 504)
(defconst elite-boyar 878)
(defconst ri-imperial-camel 521)

; spearman
(defrule
(not (civ-selected aztec))
(not (civ-selected mongol))
(not (civ-selected saracen))
(not (civ-selected turkish))
(not (civ-selected viking))
(not (civ-selected italian))
=>
(set-goal unit-a sp-att)
)

(defrule
(goal unit-a sp-att)
(wood-amount > 300)
(current-age == imperial-age)
=>
(up-add-research-cost c: ri-pikeman c: -1)
(up-add-research-cost c: ri-halberdier c: -1)
)

(defrule
(goal unit-a sp-att)
(wood-amount > 300)
(gold-amount >= 1000)
(can-research ri-pikeman)
(current-age == imperial-age)
=>
(research ri-pikeman)
)

(defrule
(goal unit-a sp-att)
(wood-amount > 300)
(current-age == imperial-age)
(can-research ri-halberdier)
=>
(research ri-halberdier)
)

(defrule
(goal unit-a sp-att)
(wood-amount > 300)
(players-unit-type-count target-player knight-line < 40)
(players-unit-type-count target-player scout-cavalry-line < 50)
(players-unit-type-count target-player tarkan-line < 44)
(players-unit-type-count target-player war-elephant-line < 28)
(players-unit-type-count target-player camel-line < 40)
(players-unit-type-count target-player cataphract-line < 40)
=>
(set-goal Sp-ear-a unit-a)
(set-goal Mon-k unit-a)
)

(defrule
(goal unit-a sp-att)
(wood-amount > 300)
(players-unit-type-count target-player magyar-huszar < 44)
(players-unit-type-count target-player elite-magyar-huszar < 40)
(players-unit-type-count target-player boyar < 44)
(players-unit-type-count target-player elite-boyar < 40)
(or
(players-unit-type-count target-player skirmisher-line > 50)
(or
(players-unit-type-count target-player archer-line > 50)
(players-unit-type-count target-player cavalry-archer-line > 50)
)
)
=>
(set-goal Sp-ear-a unit-a)
(set-goal Mon-k unit-a)
)

;------
; militia
(defrule
(civ-selected briton)
(civ-selected chinese)
(civ-selected italian)
(civ-selected mongol)
(civ-selected spanish)
(civ-selected turkish)
(unit-type-count-total militiaman-line < soldiermin)
=>
(set-goal Milita-a unit-a)
)

(defrule
(not (civ-selected hun))
(not (civ-selected mayan))
(not (civ-selected khmer))
=>
(set-goal Bi-gman i-n)
)
(defrule
(or(players-unit-type-count any-enemy knight-line >= 3)
(players-unit-type-count any-enemy spearman-line >= 3))
=>
(set-goal Bi-gman i-n)
)
(defrule
(goal Bi-gman i-n)
(food-amount >= 1058)
(gold-amount >= 858)
(or(and(current-age == castle-age)
(up-research-status c: imperial-age == research-pending))
(current-age == imperial-age))
(research-completed ri-man-at-arms)
(unit-type-count-total militiaman-line < soldiermin)
=>
(train militia)
)

(defrule
(goal Milita-a unit-a)
(current-age == imperial-age)
=>
(up-add-research-cost c: ri-man-at-arms c: -1)
(up-add-research-cost c: ri-long-swordsman c: -1)
(up-add-research-cost c: ri-two-handed-swordsman c: -1)
(up-add-research-cost c: ri-champion c: -1)
)

(defrule
(goal Bi-gman i-n)
(current-age == imperial-age)
(can-research ri-man-at-arms)
=>
(research ri-man-at-arms)
)

(defrule
(goal Milita-a unit-a)
(current-age == imperial-age)
(can-research ri-long-swordsman)
=>
(research ri-long-swordsman)
)

(defrule
(goal Milita-a unit-a)
(current-age == imperial-age)
(can-research ri-two-handed-swordsman)
=>
(research ri-two-handed-swordsman)
)

(defrule
(goal Milita-a unit-a)
(current-age == imperial-age)
(can-research ri-champion)
=>
(research ri-champion)
)

(defrule
(goal Bi-gman i-n)
(or
(players-unit-type-count target-player militiaman-line > 30)
(or
(players-unit-type-count target-player eagle-warrior-line > 30)
(players-unit-type-count target-player spearman-line > 40)
)
)
(unit-type-count-total militiaman-line < medium)
=>
(set-goal Milita-a unit-a)
(set-goal Mon-k unit-a)
)

;------
; archer
(defrule
(civ-selected byzantine)
(civ-selected incan)
(civ-selected japanese)
(civ-selected magyar)
(civ-selected viking)
(unit-type-count-total archer-line < soldiermin)
=>
(set-goal Arc-her unit-a)
)

(defrule
(not (civ-selected celtic))
(not (civ-selected frankish))
(not (civ-selected gothic))
(not (civ-selected hun))
(not (civ-selected khmer))
=>
(set-goal  unit-a Arc-her)
)

(defrule
(not (civ-selected spanish))
(not (civ-selected slavic))
(not (civ-selected teutonic))
(not (civ-selected turkish))
=>
(set-goal  unit-a Arc-her)
)

(defrule
(goal  unit-a Arc-her)
=>
(up-add-research-cost c: ri-crossbow c: -1)
(up-add-research-cost c: ri-arbalest c: -1)
)

(defrule
(goal  unit-a Arc-her)
(or(current-age == imperial-age)
(gold-amount >= 1000))
(can-research ri-crossbow)
=>
(research ri-crossbow)
)

(defrule
(goal  unit-a Arc-her)
(current-age == imperial-age)
(can-research ri-arbalest)
=>
(research ri-arbalest)
)

(defrule
(goal  unit-a Arc-her)
(or
(players-unit-type-count target-player knight-line < 5)
(or
(players-unit-type-count target-player scout-cavalry-line < 5)
(players-unit-type-count target-player camel-line < 5)
)
)
(unit-type-count-total archer-line < medium)
=>
(set-goal Arc-her unit-a)
)

(defrule
(goal Arc-her unit-a)
(population >= 100)
(building-type-count-total town-center >= 2)
(building-type-count-total archery-range < 3)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: archery-range)
(build archery-range)
)

;------------
;knight
; === Exclude some civs, then set goal units ===

(defrule
(not (civ-selected viking))
(not (civ-selected slavic))
(not (civ-selected mongol))
(not (civ-selected magyar))
(not (civ-selected mayan))
(not (civ-selected aztec))
=>
(set-goal unit-a hand-a)
)

(defrule
(not (civ-selected incan))
(not (civ-selected hun))
(not (civ-selected briton))
(not (civ-selected chinese))
(not (civ-selected celtic))
=>
(set-goal unit-a hand-a)
)

(defrule
(or
(or
(or
(or (civ-selected byzantine) (civ-selected frankish))
(civ-selected khmer)
)
(civ-selected spanish)
)
(civ-selected teutonic)
)
=>
(set-goal Knight unit-a)
(set-goal hand-a unit-a)
)

(defrule
(goal Knight unit-a)
=>
(up-add-research-cost c: ri-cavalier c: -1)
(up-add-research-cost c: ri-paladin c: -1)
)

(defrule
(goal hand-a unit-a)
(current-age == imperial-age)
=>
(up-add-research-cost c: ri-chemistry c: -1)
)

(defrule
(goal hand-a unit-a)
(current-age == imperial-age)
(can-research ri-chemistry)
=>
(research ri-chemistry)
)

(defrule
(current-age == imperial-age)
(building-type-count-total town-center >= 2)
(building-type-count-total university < 1)
(can-build university)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: university)
(build university)
)

(defrule
(players-unit-type-count target-player militiaman-line > 3)
(unit-type-count-total knight-line < soldiermax)
=>
(set-goal Knight unit-a)
(set-goal Mon-k unit-a)
)

;-----
; camel
; (defrule (civ-selected indian) (players-unit-type-count target-player spearman-line < 10) => (set-goal unit-a cam-a))

(defrule
(goal unit-a cam-a)
=>
(up-add-research-cost c: ri-heavy-camel c: -1)
(up-add-research-cost c: ri-imperial-camel c: -1)
)

(defrule
(goal unit-a cam-a)
(current-age == imperial-age)
(can-research ri-heavy-camel)
=>
(research ri-heavy-camel)
)

(defrule
(goal unit-a cam-a)
(current-age == imperial-age)
(can-research ri-imperial-camel)
=>
(set-goal cam-a unit-a)
(research ri-imperial-camel)
)

; ----
; skirm
(defrule
(research-completed ri-elite-skirmisher)
(wood-amount > 300)
(unit-type-count-total skirmisher-line < small)
=>
(train skirmisher-line)
)

(defrule
(players-unit-type-count target-player archer-line >= 10)
(current-age == imperial-age)
(can-research ri-elite-skirmisher)
=>
(research ri-elite-skirmisher)
)

; mangonel
(defrule
(goal Man-gonel unit-a)
(current-age == imperial-age)
=>
(up-add-research-cost c: ri-onager c: -1)
(up-add-research-cost c: ri-siege-onager c: -1)
)

(defrule
(goal Man-gonel unit-a)
(current-age == imperial-age)
(can-research ri-onager)
=>
(research ri-onager)
)

(defrule
(goal Man-gonel unit-a)
(current-age == imperial-age)
(can-research ri-siege-onager)
=>
(research ri-siege-onager)
)

(defrule
(or
(players-unit-type-count target-player skirmisher-line > 15)
(or
(players-unit-type-count target-player archer-line > 15)
(players-unit-type-count target-player cavalry-archer-line > 15)
)
)
=>
(set-goal Man-gonel unit-a)
)

; ------
; battering-ram
(defrule
(or
(or
(or
(or
(players-unit-type-count any-enemy battering-ram-line >= 1)
(players-unit-type-count any-enemy trebuchet >= 1)
)
(players-unit-type-count any-enemy scorpion-line >= 1)
)
(players-unit-type-count any-enemy mangonel-line >= 1)
)
(players-unit-type-count any-enemy monk >= 1)
)
(unit-type-count-total scout-cavalry < 3)
=>
(train scout-cavalry)
)

(defrule
(or
(players-unit-type-count any-enemy 42 >= 1)
(players-unit-type-count any-enemy battering-ram-line >= 3)
)
(unit-type-count-total battering-ram-line < 3)
=>
(set-goal ram-line unit-a)
)

(defrule
(enemy-buildings-in-town)
(or
(or
(players-building-type-count any-enemy castle >= 1)
(players-building-type-count any-enemy town-center >= 3)
)
(players-building-type-count any-enemy watch-tower >= 3)
)
(unit-type-count-total battering-ram-line < 3)
=>
(set-goal ram-line unit-a)
)

(defrule
(current-age == imperial-age)
(goal ram-line unit-a)
=>
(up-add-research-cost c: ri-capped-ram c: -1)
(up-add-research-cost c: ri-siege-ram c: -1)
)

(defrule
(current-age == imperial-age)
(goal ram-line unit-a)
(can-research ri-capped-ram)
=>
(research ri-capped-ram)
)

(defrule
(current-age == imperial-age)
(goal ram-line unit-a)
(can-research ri-siege-ram)
=>
(research ri-siege-ram)
)

;-------
; train

(defrule
(and (current-age == imperial-age) (town-under-attack))
=>
(set-goal i m)
)

(defrule
(unit-type-count-total villager >= 50)
=>
(set-goal i m)
)

(defrule
(or
(or
(or
(or
(or
(civ-selected briton)
(civ-selected mongol)
)
(civ-selected turkish)
)
(civ-selected byzantine)
)
(civ-selected incan)
)
(civ-selected chinese)
)
(civ-selected saracen)
=>
(set-goal cas-a unit-a)
)

(defrule
(or
(or
(or
(or
(or
(civ-selected gothic)
(civ-selected japanese)
)
(civ-selected italian)
)
(civ-selected teutonic)
)
(civ-selected spanish)
)
(civ-selected viking)
)
(civ-selected magyar)
=>
(set-goal cas-a unit-a)
)

(defrule
(goal cas-a unit-a)
(research-completed my-unique-unit-upgrade)
(unit-type-count-total my-unique-unit-line < medium)
=>
(train my-unique-unit)
)
(defrule
(goal cas-a unit-a)
(research-completed my-unique-unit-upgrade)
(unit-type-count-total my-unique-unit-line < medium)
=>
(train my-unique-unit-line)
)

(defrule
(current-age == castle-age)
(food-amount >= 1058)
(gold-amount >= 858)
=>
(train knight-line)
)
(defrule
(current-age == imperial-age)
(goal Knight unit-a)
=>
(train knight-line)
)
; === Infantry & Cavalry Upgrades ===
(defrule
(current-age == imperial-age)
(can-research ri-forging)
=>
(research ri-forging)
)

(defrule
(current-age == imperial-age)
(can-research ri-iron-casting)
=>
(research ri-iron-casting)
)

(defrule
(current-age == imperial-age)
(can-research ri-blast-furnace)
=>
(research ri-blast-furnace)
)
(defrule
(goal Knight unit-a)
(current-age == imperial-age)
(can-research ri-cavalier)
=>
(research ri-cavalier)
)

(defrule
(goal Knight unit-a)
(current-age == imperial-age)
(can-research ri-paladin)
=>
(research ri-paladin)
)
(defrule
(goal Knight unit-a)
(current-age == imperial-age)
(can-research ri-husbandry)
=>
(research ri-husbandry)
)
(defrule
(up-research-status c: imperial-age == research-pending)
=>
(train knight-line)
)
(defrule
(current-age == castle-age)
(town-under-attack)
=>
(train knight-line)
)

(defrule
(current-age == imperial-age)
(goal Milita-a unit-a)
;(research-completed ri-long-swordsman)
=>
(train militia)
)

(defrule
(current-age == imperial-age)
(goal Sp-ear-a unit-a)
;(research-completed ri-halberdier)
=>
(train spearman-line)
)

(defrule
(current-age == imperial-age)
(goal Arc-her unit-a)
;(research-completed ri-arbalest)
(unit-type-count-total archer-line < 20)
=>
(train archer-line)
)

(defrule
(goal Man-gonel unit-a)
(unit-type-count-total mangonel-line < tiny)
=>
(train mangonel-line)
)

(defrule
(current-age == imperial-age)
(goal Mon-k unit-a)
(unit-type-count-total monk < 7)
=>
(train monk)
)

; Train hand-cannoneers in Imperial Age if goal hand-cannoneer is active
(defrule
(current-age >= imperial-age)
(goal hand-a unit-a)
(unit-type-count-total hand-cannoneer < 20)
=>
(train hand-cannoneer)
)
(defrule
(building-type-count-total castle >= 1)
(building-type-count-total town-center >= 3)	; Castle exists                    ; Ballista Elephant ID
(gold-amount >= 800)
=>
(set-goal domrei jak))
(defrule
(goal domrei jak)
(current-age >= imperial-age)
(building-type-count-total castle > 0)  ; check if Castle exists (82 = Castle ID)
(unit-type-count-total battle-elephant < 20)
(building-type-count-total stable >= 2)
(can-train battle-elephant)                     ; Battle Elephant ID
=>
(train battle-elephant))
(defrule
(goal domrei jak)
(current-age >= imperial-age)
(building-type-count-total castle > 0)  ; Castle exists
(unit-type-count-total ballista-elephant-line < 20)
(building-type-count-total stable >= 2)
(can-train ballista-elephant-line)                     ; Ballista Elephant ID
=>
(train ballista-elephant-line))

(defrule
(current-age >= imperial-age)
(goal domrei jak)
(building-type-count-total barracks < 4)
(up-pending-objects c: barracks < 4)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: barracks)
(build barracks)
;(set-goal housing-goal 0)
)


(defrule(current-age == imperial-age)(unit-type-count-total bombard-cannon < 10)(can-train bombard-cannon)=>(train bombard-cannon))
; Train Camel-line in Imperial Age if goal camel-line is active
(defrule
(current-age == imperial-age)
(goal cam-a unit-a)
(unit-type-count-total camel-line < 40)
=>
(train camel-line)
)

; === Siege ===
(defrule
(goal ram-line unit-a)
(current-age == imperial-age)
(unit-type-count-total battering-ram-line < 3)
=>
(train battering-ram-line)
)

(defrule
(current-age == imperial-age)
(unit-type-count-total cannon-galleon-line < small)
=>
(train cannon-galleon-line)
)

; === Navy & Fishing ===
(defrule
(players-unit-type-count every-enemy galley-line == 0)
(players-unit-type-count every-enemy fire-ship-line == 0)
(unit-type-count-total fishing-ship < 13)
(can-train fishing-ship)
=>
(train fishing-ship)
)

(defrule
(players-unit-type-count every-enemy galley-line == 0)
(players-unit-type-count every-enemy fire-ship-line == 0)
(unit-type-count-total galley-line < 4)
(can-train galley-line)
=>
(train galley-line)
)

(defrule
(unit-type-count-total fire-ship-line < 6)
(nand
(players-unit-type-count focus-player galley-line > 1)
(players-unit-type-count focus-player fire-ship-line > 1)
)
(can-train fire-ship-line)
=>
(train fire-ship-line)
)

; === Infantry (Militia) ===
(defrule
(or
(current-age == dark-age)
(current-age == feudal-age)
)
(food-amount >= 580)
(unit-type-count-total militiaman-line < 2)
(up-enemy-units-in-town >= 2)
=>
(train militia)
)

; === Monks ===
(defrule
(current-age == imperial-age)
(unit-type-count-total monk < 3)
(can-train monk)
=>
(train monk)
)

; === Trebuchets ===
(defrule
(current-age == imperial-age)
(unit-type-count-total trebuchet < 3)
(can-train trebuchet)
=>
(train trebuchet)
)

; === Trade ===
(defrule
(players-building-type-count any-ally market >= 1)
(unit-type-count-total trade-cart < 5)
(can-train trade-cart)
=>
(train trade-cart)
)

;----
; ================================
; Military initialization rule
; ================================
(defrule
(true)
=>
; Group & Idle behavior
(set-strategic-number sn-group-form-distance 24)
(set-strategic-number sn-consecutive-idle-unit-limit 0)

; Attack behavior
(set-strategic-number sn-percent-attack-soldiers 100)
(set-strategic-number sn-attack-winning-player 1)
(set-strategic-number sn-attack-winning-player-factor 50) ; balanced value
(set-strategic-number sn-attack-intelligence 1)

; Building behavior
(set-strategic-number sn-build-frequency 1) ; helps retry interrupted builds
(set-strategic-number sn-number-build-attempts-before-skip 5)
(set-strategic-number sn-max-skips-per-attempt 5)

; Cooperative play
(set-strategic-number sn-coop-share-attacking 1)
(set-strategic-number sn-coop-share-information 1)
(set-strategic-number sn-coop-share-attacking-interval 5)

; Garrison & siege
(set-strategic-number sn-garrison-rams 0)

; Target evaluation (combat priorities)
(set-strategic-number sn-target-evaluation-in-progress 0)
(set-strategic-number sn-target-evaluation-boat 0)
(set-strategic-number sn-target-evaluation-rof 0)
(set-strategic-number sn-target-evaluation-continent 0)
(set-strategic-number sn-target-evaluation-siege-weapon 50)
(set-strategic-number sn-target-evaluation-time-kill-ratio 0)
(set-strategic-number sn-target-evaluation-damage-capability 1)
(set-strategic-number sn-target-evaluation-kills 0)
(set-strategic-number sn-target-evaluation-randomness 0)
(set-strategic-number sn-target-evaluation-attack-attempts 0)
(set-strategic-number sn-target-evaluation-range 20) ; positive distance value
(disable-self))
; === Attack enemy base when population reaches 200 ===
(defrule
(population >= 220)
(unit-type-count-total trebuchet >= 3)
;(military-unit-exists)  ; checks if there are any soldiers
=>
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
;(attack-now)
(set-goal treb chet)
(disable-self))          ; send units to enemy base
(defrule
(population >= 220)
(unit-type-count-total trebuchet < 0)
;(military-unit-exists)  ; checks if there are any soldiers
=>
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
(set-goal treb chet)
(disable-self))          ; send units to enemy base

(defrule
(population >= 300)
(unit-type-count-total trebuchet >= 3)
;(military-unit-exists)  ; checks if there are any soldiers
=>
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
(set-goal treb chet)
;(attack-now)
(disable-self))          ; send units to enemy base
(defrule
(population >= 300)
(unit-type-count-total trebuchet < 0)
;(military-unit-exists)  ; checks if there are any soldiers
=>
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
(set-goal treb chet)
(disable-self))          ; send units to enemy base

(defrule
(population >= 400)
(unit-type-count-total trebuchet >= 3)
;(military-unit-exists)  ; checks if there are any soldiers
=>
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
;(attack-now)
(set-goal treb chet)
(disable-self))          ; send units to enemy base
(defrule
(population >= 400)
(unit-type-count-total trebuchet < 0)
;(military-unit-exists)  ; checks if there are any soldiers
=>
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
(set-goal treb chet)
(disable-self))          ; send units to enemy base

(defrule
(population >= 450)
(unit-type-count-total trebuchet >= 0)
;(military-unit-exists)  ; checks if there are any soldiers
=>
(set-strategic-number 947 4)  ; attack group spacing
(set-strategic-number 879 1)  ; attack group cohesion
;(attack-now)          ; send units to enemy base
(set-goal treb chet)
(disable-self))

(defrule
(players-building-type-count focus-player gate > 0)
(players-building-type-count focus-player stone-wall-line > 0)
(current-age == imperial-age)
(unit-type-count-total battering-ram-line < 3)
=>
(train battering-ram-line)
)

;research
; === Unique Unit Upgrade ===
(defrule
(goal cas-a unit-a)
(building-type-count-total town-center >= 3)
(can-research my-unique-unit-upgrade)
=>
(research my-unique-unit-upgrade)
)

; === Imperial Age Research Adjustments ===
(defrule
(current-age == imperial-age)
=>
(up-add-research-cost c: -1 c: -1)
(set-goal i m)
)

; === Archery Upgrades ===
(defrule
(goal Arc-her unit-a)
(population >= 200)
(current-age == imperial-age)
(can-research ri-fletching)
=>
(research ri-fletching)
)
(defrule
(goal hand-a unit-a)
(population >= 200)
(current-age == imperial-age)
(can-research ri-fletching)
=>
(research ri-fletching)
)

(defrule
(goal hand-a unit-a)
(population >= 200)
(can-research ri-bodkin-arrow)
=>
(research ri-bodkin-arrow)
)

(defrule
(goal hand-a unit-a)
(population >= 200)
(can-research ri-bracer)
=>
(research ri-bracer)
)

(defrule
(goal hand-a unit-a)
(current-age == imperial-age)
(population >= 200)
;(building-type-count-total town-center >= 3)
(can-research ri-padded-archer-armor)
=>
(research ri-padded-archer-armor)
)

(defrule
(current-age == imperial-age)
(population >= 200)
;(building-type-count-total town-center >= 3)
(can-research ri-leather-archer-armor)
=>
(research ri-leather-archer-armor)
)

(defrule
(current-age == imperial-age)
(population >= 200)
;(building-type-count-total town-center >= 3)
(can-research ri-ring-archer-armor)
=>
(research ri-ring-archer-armor)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-scale-barding)
=>
(research ri-scale-barding)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-chain-barding)
=>
(research ri-chain-barding)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-plate-barding)
=>
(research ri-plate-barding)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-scale-mail)
=>
(research ri-scale-mail)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-chain-mail)
=>
(research ri-chain-mail)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-plate-mail)
=>
(research ri-plate-mail)
)

; === Economic Upgrades (Gold / Banking) ===
(defrule
(goal m i)
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-coinage)
=>
(research ri-coinage)
)

(defrule
(goal m i)
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-banking)
=>
(research ri-banking)
)

; === Bombard Tower ===
;(defrule
;    (goal hand-a unit-a)
;	(current-age == imperial-age)
;	(building-type-count-total town-center >= 3)
;    (can-research ri-bombard-tower)
;=>
;    (research ri-bombard-tower)
;)

; === Feudal ===
(defrule
(current-age == imperial-age)
=>
(research ri-loom)
)

; === Wheelbarrow & Hand Cart Adjustments ===
(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
=>
(up-add-research-cost c: ri-wheel-barrow c: -1)
(up-add-research-cost c: ri-hand-cart c: -1)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 2)
(can-research ri-wheel-barrow)
=>
(research ri-wheel-barrow)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-hand-cart)
=>
(research ri-hand-cart)
)

; === Monastery Upgrades ===
(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-sanctity)
=>
(research ri-sanctity)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-redemption)
=>
(research ri-redemption)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-atonement)
=>
(research ri-atonement)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-illumination)
=>
(research ri-illumination)
)

; === Mining & Lumber Upgrades ===
(defrule
(current-age == imperial-age)
(can-research ri-gold-mining)
=>
(research ri-gold-mining)
)

(defrule
(current-age == imperial-age)
(population >= 60)
(can-research ri-gold-shaft-mining)
=>
(research ri-gold-shaft-mining)
)

(defrule
(current-age == imperial-age)
(population >= 60)
(can-research ri-stone-mining)
=>
(research ri-stone-mining)
)

(defrule
(current-age == imperial-age)
(can-research ri-double-bit-axe)
=>
(research ri-double-bit-axe)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 2)
(can-research ri-bow-saw)
=>
(research ri-bow-saw)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 2)
(can-research ri-two-man-saw)
=>
(research ri-two-man-saw)
)

; === Farming Upgrades ===
(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-horse-collar)
=>
(research ri-horse-collar)
)

(defrule
(current-age == imperial-age)
(can-research ri-heavy-plow)
=>
(research ri-heavy-plow)
)

(defrule
(current-age >= imperial-age)
;(unit-type-count-total villager >= 50)
(can-research ri-crop-rotation)
=>
(research ri-crop-rotation)
)

; === Military Production Speed & Siege ===
(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-conscription)
=>
(research ri-conscription)
)

(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-siege-engineers)
=>
(research ri-siege-engineers)
)

; === Building Upgrades ===
(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(can-research ri-masonry)
=>
(research ri-masonry)
)

; === Special Case: Low Gold, Ships, and War Galley ===
(defrule
(current-age == imperial-age)
;(building-type-count-total town-center >= 3)
(unit-type-count fishing-ship >= 10)
(research-completed ri-hand-cart)
(can-research ri-war-galley)
=>
(research ri-war-galley)
)

;---

;----------------------------------------------------------------------------

; ======================================================
; Imperial-Age 500 Population / 32 Farms
; (Valid AoE2:DE AI script)
; ======================================================

(defconst target-pop-room   500)   ; total pop space wanted
(defconst target-farms      32)    ; number of farms wanted

; ---------- Build houses until we can reach 500 population ----------

; ---------- Stop once 500-pop room is available ----------
(defrule
(current-age == imperial-age)
(housing-headroom >= target-pop-room)
=>
(disable-self)
)

;(defrule
; (or(current-age == imperial-age)
; (current-age == castle-age))
; (building-type-count-total house > 0)
;=>
; (up-cc-send-cheat "black rider")
; (up-cc-send-cheat "jack be nimble")
; (up-cc-send-cheat "red rider")
; (up-cc-send-cheat "jon snow")
; (up-cc-send-cheat "0 canada")
; (up-cc-send-cheat "torpedo [#]")
;(chat-local-to-self "black rider")
; (disable-self)
;)
(defconst cc-a 99)
(defconst cc-off 98)
(defconst cc-on 97)

(defrule
(wood-amount < 500)
=>
(set-goal cc-a cc-on)
; (chat-local-to-self "1")
)
(defrule
(wood-amount > 800)
(gold-amount > 500)
=>
(set-goal cc-a cc-off)
; (chat-local-to-self "0")
)

(defrule
(goal cc-a cc-on)
(or(current-age == imperial-age)
(current-age == castle-age))
(wood-amount < 1000)
;(gold-amount < 800)
;(building-type-count-total market > 0)
=>
;(up-cc-send-cheat "lumberjack")
(cc-add-resource wood 500)
(chat-local-to-self "add 1")
)

(defrule
(current-age == castle-age)
(building-type-count-total market < 1)
(can-build market)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: market)
(build market)
(set-goal cc-a cc-on)
(chat-local-to-self "add 2")
(disable-self)
)
(defrule
(wood-amount > 1000)
=>
(cc-add-resource wood -500)
(disable-self)
)
(defrule
(or(or(current-age == imperial-age)
(current-age == castle-age))
(up-research-status c: imperial-age == research-pending))
(goal cc-a cc-on)
(building-type-count-total barracks < 4)
(up-pending-objects c: barracks < 7)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: barracks)
(build barracks)
)
(defrule
(or(or(current-age == imperial-age)
(current-age == castle-age))
(up-research-status c: imperial-age == research-pending))
(goal cc-a cc-on)
(building-type-count-total stable < 4)
(up-pending-objects c: stable < 7)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: stable)
(build stable)
)
(defrule
(or(or(current-age == imperial-age)
(current-age == castle-age))
(up-research-status c: imperial-age == research-pending))
(goal cc-a cc-on)
(building-type-count-total archery-range < 4)
(up-pending-objects c: archery-range < 7)
=>
(up-set-placement-data my-player-number 2 c: 17)
(set-strategic-number sn-placement-zone-size 2)
(set-strategic-number sn-placement-fail-delta 0)
(up-build place-control 0 c: archery-range)
(build archery-range)
)
