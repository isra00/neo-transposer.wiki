DOCUMENTO DE TRABAJO DE 2016, BASADO EN [#44](https://github.com/isra00/neo-transposer/issues/44)

Dadas las transposiciones:

1. centered1
2. centered2
3. notEquivalent1 (y quizá notEquivalent2)
4. artisticallyAdjusted
5. compatibleWithPeople

decidir cuáles se muestran al usuario, en qué orden y con qué apariencia.

Algunas pinceladas...

a) La artisticallyAdjusted viene a sustituir a la centered1, y su equivalente con capo, a la centered2. Las notEquivalent se calculan sobre la artisticallyAdjusted, lo cual puede llevar a un desfase de hasta -1-1 o +1+1 con respecto a la centered. Pero... si hay ajusted, ¿deberíamos ofrecer notEquivalent? Sí, como segunda opción.

b) El nuevo sistema de puntuaciones (#25) evita en bastantes casos la necesidad de la centered2. Es verdad que hay casos complicados, pero en ellos también pueden aparecer las otras transposiciones con acordes más fáciles.

c) Cuando no hay people pero sí hay notEquivalent, la notEquivalent viene a sustituir la centered2, de forma que se muestran 2 transposiciones como máximo. Así se implementa lo dicho en b).

d) Actualmente, la notEquivalentNoCapo siempre precede a notEquivalentWithCapo. Teniendo en cuenta lo dicho en a), la decisión con capo vs sin capo no tiene en cuenta temas de artisticallyAdjust.

e) compatibleWithPeople: si la hay, se presenta como "compatible con el pueblo" ANTES de la centered/adjusted.

### Casuística

| Transposición disponible / orden | caso | caso | caso | caso |
| --: | :-: | :-: | :-: | :-: |
| centered | ✓ | ✓ | ✓ | ✓ |
| adjusted | ✓? | ✓? | ✓? | ✓? |
| notEquivalent |  | ✓ |  | ✓ |
| compatPeople |  |  | ✓ | ✓ |
| 1 | centered/adjusted | centered/adjusted | compatPeople | compatPeople |
| 2 | centered2 | notEquivalent | centered/adj | centered/adj |
| 3 |  |  |  | notEquivalent |

### Pseudo-implementación

```
class Transposition
{
    const TYPE_CENTERED          = 0;
    const TYPE_NOT_EQUIVALENT    = 1;
    const TYPE_COMPATIBLE_PEOPLE = 2;
}

----------------------

list($centered1, $centered2) = $automaticTransposer->getCenteredTranspositions(2);

$transpositionsToShow[] = $centered1;
$transpositionsToShow[] = $automaticTransposer->getNotEquivalent();

if ($compatiblePeople = getCompatiblePeople())
{
    array_unshift($transpositionsToShow, $compatiblePeople);
}

if (count($transpositionsToShow) < 2)
{
    $transpositionsToShow[] = $centered2;
}
```

Después de varias pruebas con cantos reales:
 - En muchos casos el compatible no es posible. Si se baja o sube sin llegar a estar dentro del peopleVoiceRange, ¿de qué sirve?
 - En general, con la compatible solo lograremos poner todas las transposiciones en el límite inferior del cantor.

Si se ofrece, habrá que ofrecerla como última opción, y quizá limitándola a no acercarse demasiado al límite inferior.