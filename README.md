# constellation-pegase-TRAORE-Portio-Rasmata-Delida
import turtle

# ── Fond noir ──────────────────────────────────────────────
ecran = turtle.Screen()
ecran.bgcolor("black")
ecran.title("Pegase — cheval aile")
ecran.setup(800, 600)

stylo = turtle.Turtle()
stylo.hideturtle()
stylo.speed(0)
stylo.penup()

# ══════════════════════════════════════════════════════════
#  LISTE DE TUPLES — chaque tuple = (x, y) d'une étoile
#  La forme dessine un cheval ailé vu de côté
# ══════════════════════════════════════════════════════════
etoiles = [
    # -- Tête --
    (-220,  120),   # 0  bout du museau
    (-190,  150),   # 1  mâchoire
    (-160,  170),   # 2  joue
    (-130,  175),   # 3  front
    (-110,  160),   # 4  oreille
    (-120,  140),   # 5  nuque

    # -- Corps --
    ( -80,  110),   # 6  encolure
    ( -30,   80),   # 7  poitrail
    (  50,   70),   # 8  dos avant
    ( 130,   80),   # 9  milieu du dos
    ( 200,   70),   # 10 croupe
    ( 230,   50),   # 11 queue haute
    ( 250,   20),   # 12 queue basse

    # -- Ventre --
    ( 180,  -10),   # 13 ventre arrière
    (  60,  -20),   # 14 ventre milieu
    ( -20,  -10),   # 15 ventre avant

    # -- Pattes avant --
    ( -10,  -40),   # 16 hanche avant
    ( -20,  -90),   # 17 genou avant
    ( -30, -140),   # 18 sabot avant gauche
    (  20,  -90),   # 19 genou avant droit
    (  10, -140),   # 20 sabot avant droit

    # -- Pattes arrière --
    ( 160,  -30),   # 21 hanche arrière
    ( 150,  -90),   # 22 genou arrière
    ( 140, -140),   # 23 sabot arrière gauche
    ( 190,  -90),   # 24 genou arrière droit
    ( 180, -140),   # 25 sabot arrière droit

    # -- Aile gauche (haute) --
    (  30,  100),   # 26 base aile
    (  10,  170),   # 27 aile montée
    ( -20,  230),   # 28 pointe aile haute
    (  60,  210),   # 29 milieu aile
    ( 110,  240),   # 30 pointe aile droite
    ( 140,  180),   # 31 bord aile bas
    ( 100,  130),   # 32 retour base aile
]

# ══════════════════════════════════════════════════════════
#  LIGNES — tuples (i, j) = relier étoile i à étoile j
# ══════════════════════════════════════════════════════════
lignes = [
    # Tête
    (0, 1), (1, 2), (2, 3), (3, 4), (4, 5), (5, 6),
    (0, 2),

    # Corps (dessus)
    (6, 7), (7, 8), (8, 9), (9, 10), (10, 11), (11, 12),

    # Corps (dessous / ventre)
    (7, 15), (15, 14), (14, 13), (13, 10),

    # Jonction dessus-dessous
    (15, 16), (14, 8), (13, 21),

    # Pattes avant
    (16, 17), (17, 18),
    (16, 19), (19, 20),

    # Pattes arrière
    (21, 22), (22, 23),
    (21, 24), (24, 25),

    # Aile
    (26, 27), (27, 28), (28, 29), (29, 30),
    (30, 31), (31, 32), (32, 26),
    (27, 29), (28, 30),

    # Aile reliée au corps
    (26, 8), (32, 9),
]

# ══════════════════════════════════════════════════════════
#  DESSIN
# ══════════════════════════════════════════════════════════

# 1. Tracer les lignes
stylo.pensize(1)
stylo.color("#3366cc")

for (i, j) in lignes:
    x1, y1 = etoiles[i]
    x2, y2 = etoiles[j]
    stylo.goto(x1, y1)
    stylo.pendown()
    stylo.goto(x2, y2)
    stylo.penup()

# 2. Dessiner les étoiles (points blancs)
for (x, y) in etoiles:
    stylo.goto(x, y)
    stylo.color("white")
    stylo.dot(8)

# 3. Titre
stylo.goto(0, -220)
stylo.color("#7799ee")
stylo.write("Constellation de Pégase", align="center", font=("Arial", 13, "bold"))

ecran.exitonclick()
