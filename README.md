CERINȚE TEMĂ
Partea 1: Modificări de Bază (Ușoare)
1.1 Extindere la 9 Clase de Fructe 

REZULTATE FINALE
| **MLP** | 62.50% | `best_MLP_20260512_134924.pth` |
| **CNN** | 70.00% | `best_CNN_20260512_134924.pth` |
| **ResNeXt** | 92.50% | `best_ResNeXt_20260512_134924.pth` |

REZULTATE FINALE
| **MLP** | 41.67% | `best_MLP_20260512_141334.pth` |
| **CNN** | 45.83% | `best_CNN_20260512_141334.pth` |
| **ResNeXt** | 84.72% | `best_ResNeXt_20260512_141334.pth` |

Interpretare seturi de date (5 clase vs. 9 clase): 
* Pe măsură ce numărul de clase a crescut de la 5 la 9, acuratețea tuturor modelelor a scăzut semnificativ.
* Desi ResNeXt a scazut si el, rămâne de departe cel mai robust model în ambele scenarii, reușind să gestioneze mai bine creșterea complexității.
* Pentru CNN acuratețea a scăzut cu peste 24%, indicând faptul că arhitectura CNN utilizată incearcă să distingă între 9 clase față de 5, dar complexitatea clasificarii devine mult mai grea.
* MLP are rezultate slabe în ambele cazuri, performanța scăzând sub 50% pentru cele 9 clase, ceea ce sugerează o capacitate limitată de a extrage caracteristici complexe.

Concluzie:
ResNeXt este modelul recomandat, oferind o precizie cu peste 20% mai mare decât CNN și MLP în scenariul cu 9 clase

1.2 Ajustare Hiperparametri 

BATCH_SIZE = 32
LEARNING_RATE = 0.001
EPOCHS = 10 

REZULTATE FINALE
| **MLP** | 41.67% | `best_MLP_20260512_144705.pth` |
| **CNN** | 45.83% | `best_CNN_20260512_144705.pth` |
| **ResNeXt** | 84.72% | `best_ResNeXt_20260512_144705.pth` |

BATCH_SIZE = 32
LEARNING_RATE = 0.0001
EPOCHS = 10 

REZULTATE FINALE
| **MLP** | 41.67% | `best_MLP_20260512_152559.pth` |
| **CNN** | 45.83% | `best_CNN_20260512_152559.pth` |
| **ResNeXt** | 84.72% | `best_ResNeXt_20260512_152559.pth` |

BATCH_SIZE = 32
LEARNING_RATE =  0.01
EPOCHS = 10 

REZULTATE FINALE
| **MLP** | 38.89% | `best_MLP_20260512_155025.pth` |
| **CNN** | 36.11% | `best_CNN_20260512_155025.pth` |
| **ResNeXt** | 81.94% | `best_ResNeXt_20260512_155025.pth` |

BATCH_SIZE = 8
LEARNING_RATE =  0.01
EPOCHS = 10 

REZULTATE FINALE
| **MLP** | 37.50% | `best_MLP_20260512_161612.pth` |
| **CNN** | 38.89% | `best_CNN_20260512_161612.pth` |
| **ResNeXt** | 69.44% | `best_ResNeXt_20260512_161612.pth` |

BATCH_SIZE = 8
LEARNING_RATE =  0.01
EPOCHS = 30 

REZULTATE FINALE
| **MLP** | 37.50% | `best_MLP_20260512_184227.pth` |
| **CNN** | 47.22% | `best_CNN_20260512_184227.pth` |
| **ResNeXt** | 38.89% | `best_ResNeXt_20260512_184227.pth` |

BATCH_SIZE = 16
LEARNING_RATE =  0.0001
EPOCHS = 30 

REZULTATE FINALE
| **MLP** | 50.00% | `best_MLP_20260512_190135.pth` |
| **CNN** | 51.39% | `best_CNN_20260512_190135.pth` |
| **ResNeXt** | 93.06% | `best_ResNeXt_20260512_190135.pth` |

Cea mai buna varianta pentru toate cele 3 modele este: BATCH_SIZE = 16, LR = 0.0001, EPOCHS = 30. 
* ResNeXt (93.06%): A atins cea mai mare performanță de până acum. Un LR mic (0.0001) combinat cu un număr mare de epoci (30) a permis modelului să facă un "fine-tuning" precis.
* MLP (50.00%): Este singura variantă în care MLP-ul a atins pragul de 50%. Această arhitectură rigidă a avut nevoie de pași foarte mici și mult timp pentru a găsi o soluție stabilă
* CNN (51.39%): Arată o stabilitate mult mai bună decât în variantele cu LR mare.

La 10 epoci (BS=8), ResNeXt scade la 69.44%.
La 30 de epoci (BS=8), ResNeXt scade la 38.89%.
Un Learning Rate de 0.01 este mult prea mare pentru Transfer Learning. Modelul face pași prea mari si distruge greutățile pre-antrenate. Practic, modelul a sărit peste soluție și a început să divergeze.

1.3 Data Augmentation Suplimentară
REZULTATE FINALE - rularea initiala
| **MLP** | 41.67% | `best_MLP_20260512_141334.pth` |
| **CNN** | 45.83% | `best_CNN_20260512_141334.pth` |
| **ResNeXt** | 84.72% | `best_ResNeXt_20260512_141334.pth` |

REZULTATE FINALE - dupa transformari
| **MLP** | 41.67% | `best_MLP_20260512_201128.pth` |
| **CNN** | 54.17% | `best_CNN_20260512_201128.pth` |
| **ResNeXt** | 86.11% | `best_ResNeXt_20260512_201128.pth` |

Avand in vedere datele de mai sus, se poate spune ca Data Augmentation a adus imbunatatiri modelelor care pot procesa trasaturi spatiale si anume CNN si ResNeXt, in timp ce modelul liniar MLP a stagnat. 
* CNN - Cel mai mare salt: Acuratețea a crescut de la 45.83% la 54.17% (+8.34%). Aceasta este o dovadă clară că transformările aplicate (rotații, crop-uri, etc.) au ajutat modelul să recunoască tipare care înainte îi scăpau, făcându-l mai robust la variații.
* ResNeXt - Rafinare: Performanța a crescut de la 84.72% la 86.11% (+1.39%). Deși creșterea este mai mică decât la CNN, este semnificativă deoarece ResNeXt era deja la un nivel înalt; augmentarea l-a ajutat să se generalizeze și mai bine pe datele de test.
* MLP - Stagnare totală: Acuratețea a rămas identică (41.67%). Acest lucru confirmă faptul că un model simplu (Multi-Layer Perceptron) nu poate profita de diversitatea vizuală adusă de augmentare, deoarece el "vede" pixelii ca pe o listă lungă de numere, fără a înțelege formele sau geometria imaginii.

Partea 2: Funcționalități Avansate (Medii)
2.1 Occludere Artificială - Random Pixel Removal
| **MLP** | 40.28% | `best_MLP_20260512_212146.pth` |
| **CNN** | 47.22% | `best_CNN_20260512_212146.pth` |
| **ResNeXt** | 29.17% | `best_ResNeXt_20260512_212146.pth` |

Deși este cea mai complexă arhitectură, ResNeXt (și modelele bazate pe grupuri de convoluții) se bazează pe detalii fine și relații ierarhice complexe între feature-uri. Eliminarea aleatorie a pixelilor poate distruge "textura" pe care aceste modele de mare adâncime au învățat să o identifice.

2.2 Dataset Custom și Evaluare Accuracy
Voi face o comparatie intre masini si bicilete.
| **MLP** | 100.00% | `best_MLP_20260512_220450.pth` |
| **CNN** | 100.00% | `best_CNN_20260512_220450.pth` |
| **ResNeXt** | 87.50%  | `best_ResNeXt_20260512_220450.pth` |

Complexitatea problemei fiind scazuta, iar setul de date fiind mic, se poate observa ca modelele MLP si CNN au invatat datele pe de rost.
Saliency maps se gasesc in folderul numit streamlit_saliency.