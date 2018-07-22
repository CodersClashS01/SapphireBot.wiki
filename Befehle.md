#### Hier findest du einen Guide zu allen Befehlen im Sapphire BOT

##### Offizielle Befehlsliste

###### Diese Tabelle kannst du auch mit dem Befehl "s!help" aufrufen!
| Argumenten Art | Beschreibung |
| ------ | ------ |
| [shutdown](#Shutdown) | Schaltet den Bot aus |
| [config](#Config) | Konfiguriert den Bot |
| [ep](#EP) | Verwaltet die EP von Nutzern |
| [clear](#Clear) | Säubert TextChannel |
| [warn](#Warn) | Verwarnt Nutzer |
| [announce](#Announce) | Schreibe Ankündigungen |
| [report](#Report) | Reporte andere Nutzer |
| [bio](#Bio) | Verwalte deine Bio |
| [rep](#Rep) | Verteile den anderen Usern einen Ruf |
| [profile](#Profile) | Öffne deine Profile-Card |
| [vote](#Vote) | Erstelle Abstimmungen |
| [shoot](#Shoot) | Erschieße Miglieder |
| [smoke](#Smoke) | Rauche eine Zigarette |
| [kiss](#Kiss) | Küsse Miglieder |
| [hug](#Hug) | Umarme Miglieder |
| [save](#Save) | Rette Miglieder |
| [cat](#Cat) | Random Katzenbilder |
| [dog](#Dog) | Random Hundebilder |
| [memes](#Memes) | Random Memes |
| [dwdwk](#dwdwk) | Das wars dann wieder komplett... |
| [coolify](#Coolify) | Lässt text cool aussehen |
| [overwatch](#Overwatch) | Checke deine Overwatch-Stats |
| [paladins](#Paladins) | Checke deine Paladins-Stats |
| [blackjack](#Blackjack) | Checke deine Paladins-Stats |

##### <a name="Argumente"></a>Argumenten Legende

| Befehl | Beschreibung |
| ------ | ------ |
| `[argument]` | Argumente die mit `[]` gekennzeichnet sind, sind verpflichtend anzugeben. |
| `<argument>` | Argumente die mit `<>` gekennzeichnet sind, werden nicht immer benötigt. |

# Befehlshilfe
## <a name="Shutdown"></a>Shutdown
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du den SapphireBot herunter Fahren. |
| Verwendung | ``s!shutdown`` |
| Alias | shutdown |
| Verwendungsort | TextChannel |
| Permissions | `BOT ADMIN` |

## <a name="Config"></a>Config
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du die in der Config-Datei stehenden Einstellungen abändern. |
| Verwendung | ``s!config [set/check/list/reset/reload] <Einstellung> <Neuer Wert>`` |
| Beispiele | |
| | ``s!config set prefix !`` - Ersetzt derzeitige Einstellung von "prefix" mit "!". |
| | ``s!config check prefix`` - Zeigt derzeitige Einstellung von "prefix".|
| | ``s!config reset`` - Setzt den Bot zurück und schaltet ihn aus.|
| | ``s!config reload`` - Lädt erneut die Config Datei.|
| Alias | config, c |
| Verwendungsort | TextChannel |
| Permissions | `BOT ADMIN` |

## <a name="EP"></a>EP
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du die EP der Mitglieder kontrollieren. |
| Verwendung | ``s!ep [set/add/take/reset] [@member] <Anzahl>`` |
| Beispiele | |
| | ``s!ep set @ConCode 33 !`` - Setzt die EP von dem Spieler "@ConCode" auf 33. |
| | ``s!ep add @ConCode 33`` - Fügt dem Spieler "@ConCode" 33 EP hinzu.|
| | ``s!ep take @ConCode 33`` - Nimmt dem Spieler "@ConCode" 33 EP weg.|
| | ``s!ep reset @ConCode`` - Setzt die EP von "@ConCode" auf "0" zurück.|
| Alias | ep |
| Verwendungsort | TextChannel |
| Permissions | `BOT ADMIN` |
| Weitere Infos | EP erhält man durch das schreiben in TextChannels. Hierbei ist die Rechnung: `Länge÷5` |
|  | Angenommen, Nachrichtenlänge = 100 Zeichen, ``100÷5 = 5``. Der Nutzer erhält 5 EP. |

## <a name="Clear"></a>Clear
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du einen Text channel säubern. |
| Verwendung | ``s!clear [2-100]`` |
| Alias | clear |
| Verwendungsort | TextChannel |
| Permissions | `Permission.MESSAGE_MANAGE` |

## <a name="Warn"></a>Warn
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du Mitglieder als Reaktion auf Regelverstöße verwarnen. |
| Verwendung | ``s!warn <-l/-c> <@Mitglied/ID> <Regelverstoß>`` |
| Argumente | |
| | `-l` - Listet alle Warns auf diesem Guild auf |
| | `-l [@Mitglied/ID]` - Listet alle Warns von diesem User auf |
| | `-c [@Mitglied/ID] [Grund]` - Verwarnt einen Nutzer |
| Alias | warn |
| Verwendungsort | TextChannel |
| Permissions | `Permission.MANAGE_SERVER` |

## <a name="Announce"></a>Announce
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du Ankündigungen oder Ähnliches mit einer Embedded Message schreiben. |
| Verwendung | ``s!announce [Title~Content Text]`` |
| Alias | announce, say |
| Verwendungsort | TextChannel |
| Permissions | `Permission.MESSAGE_MANAGE` |
| Weitere Infos | Der Titel und der Text muss, wie gezeigt, durch ein `~` getrennt werden. |
| | `s!announce Krasses Feature!~Super duper Krass!` |
| | <img src="https://i.imgur.com/ZF20Yev.png"/> |

## <a name="Report"></a>Report
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du andere Mitglieder Reporten. |
| Verwendung | ``s!warn [@Mitglied] [Regelverstoß]`` |
|  | ``s!warn set [true/false] [Team-TextChannel ID] [Role ID]`` |
| Alias | report |
| Verwendungsort | TextChannel |
| Permissions | / |
| Weitere Infos | Dieser Befehl muss explizit von den Administratoren konfiguriert werden. |
|  | Dies ist wichtig, damit er auf jedem Guild funktioniert, auf dem Dieser Bot läuft. |
| | Diese Konfiguration muss auf jedem Guild extra durchgeführt werden. |
| Konfiguration | <a href="https://i.imgur.com/XuniEjN.png"><img src="https://i.imgur.com/XuniEjN.png"></a> |

## <a name="Bio"></a>Bio
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du deine Bio verändern. |
| Verwendung | ``s!bio [set/reset] <Text>`` |
| Alias | bio|
| Verwendungsort | TextChannel |
| Permissions | / |
| Weitere Infos | <a href="https://i.imgur.com/0r4KGvN.png"><img src="https://i.imgur.com/0r4KGvN.png"></a> |

## <a name="Rep"></a>Rep
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du deine Bio verändern. |
| Verwendung | ``s!rep [+/-/set] [@Mitglied] <Anzahl>`` |
| Alias | rep |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Profile"></a>Profile
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du die "ProfileCard" von dir, oder von anderen Mitgliedern aufrufen. |
| Verwendung | ``s!profile <@Mitglied/ID>`` |
| Alias | profile, p |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Vote"></a>Vote
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du die "ProfileCard" von dir, oder von anderen Mitgliedern aufrufen. |
| Verwendung | ``vote [-c/-c -id/-q] <Channel-ID> [frage~antwort1~antwort2~antwort3~..]`` |
| Argumente | |
| | `-c` - Erstelle eine Umfrage |
| | `-c -id [Channel-ID]` - Erstelle eine Umfrage in einem anderem Channel |
| | `-q` - Beende deine aktuelle Umfrage |
| Alias | vote, poll, ask |
| Verwendungsort | TextChannel |
| Permissions | / |
| Weitere Infos | Deie Frage und die Antworten müssen, wie gezeigt, durch ein `~` getrennt werden. |
| | `s!vote -c Teste Ich Vote?~Ja~Nein~Abonniere doch ConCode!` |
| | <img src="https://i.imgur.com/syZiiWT.png"/> |

## <a name="Shoot"></a>Shoot
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du andere Mitglieder erschießen. |
| Verwendung | ``s!shoot <@Mitglied>`` |
| Alias | shoot |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Smoke"></a>Smoke
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du eine Zigarette rauchen. |
| Verwendung | ``s!smoke`` |
| Alias | smoke |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Kiss"></a>Kiss
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du andere Mitglieder romantisch küssen. |
| Verwendung | ``s!kiss <@Mitglied>`` |
| Alias | kiss |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Hug"></a>Hug
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du andere Mitglieder umarmen. |
| Verwendung | ``s!hug <@Mitglied>`` |
| Alias | hug |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Save"></a>Save
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du versuchen andere Mitglieder vor dem Zug zur retten. |
| Verwendung | ``s!save <@Mitglied>`` |
| Alias | save |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Cat"></a>Cat
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl erhällst du random Bilder von Katzen. |
| Verwendung | ``s!cat`` |
| Alias | cat |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Dog"></a>Dog
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl erhällst du random Bilder von Hunden. |
| Verwendung | ``s!dog`` |
| Alias | dog |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Memes"></a>Memes
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl erhällst du random Memes. |
| Verwendung | ``s!memes`` |
| Alias | memes |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="dwdwk"></a>dwdwk
|  |  |
| ------ | ------ |
| Erklärung | Das wars dann wieder komplett... |
| Verwendung | ``s!das_wars_dann_wieder_komplett`` |
| Alias | das_wars_dann_wieder_komplett, dwdwk |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Coolify"></a>Coolify
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst deinen Text cool machen. |
| Verwendung | ``s!coolify [Text]`` |
| Alias | cool, coolify |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Overwatch"></a>Overwatch
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du, die Stats von Overwatch-Spielern checken. |
| Verwendung | ``s!overwatch profile [BattleTag#BattleID] [pc/...]`` |
|  | ``s!overwatch hero [BattleTag#BattleID] [pc/...] [dVa/ana/...]`` |
| Beispiele | |
| | ``s!overwatch profile ConGaming#21333 pc`` - Zeigt alle Profil-Stats von "ConGaming#21333" an. |
| | ``s!overwatch hero ConGaming#21333 pc dva`` - Zeigt alle Helden-Stats von "ConGaming#21333" mit "dva" an|
| Alias | overwatch, ow |
| Plattformen | ``pc``, ``ps4``, ``xbox`` |
| Helden | ``ana``, ``bastion``, ``brigitte``, ``dVa``, ``doomfist``, ``genji``, ``hanzo``, ``junkrat``, ``lucio``, ``mccree``, ``mei``, ``mercy``, ``moira``, ``orisa``, ``pharah``, ``reaper``, ``reinhardt``, ``roadhog``, ``soldier76``, ``sombra``, ``symmetra``, ``torbjorn``, ``tracer``, ``widowmaker``, ``winston``, ``zarya``, ``zenyatta`` |
| Verwendungsort | TextChannel |
| Permissions | / |

## <a name="Paladins"></a>Paladins
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du Stats aus Paladins auslesen. |
| Verwendung | ``s!paladins [Spielername]`` |
| Alias | paladins, pal |
| Verwendungsort | TextChannel |
| Permissions | / |
| Weitere Infos | Zur Zeit können nur Stats, aus den PC Servern von Paladins ausgelesen werden. |

## <a name="Blackjack"></a>Blackjack
|  |  |
| ------ | ------ |
| Erklärung | Mit diesem Befehl kannst du Blackjack spielen. |
| Verwendung | ``s!blackjack [-s/leave/end/hit/stand] <create/join/start> <Angabe>`` |
| Beispiele | |
| | ``s!blackjack s create`` - Erstellt eine neue Session. |
| | ``s!blackjack s join [SessionID]`` - Titt einer bestehenden Session bei. |
| | ``s!blackjack s start`` - Startet die derzeitige Session, falls du der Host bist. |
| | ``s!blackjack hit`` - Zieht eine neue Karte vom Croupier. |
| | ``s!blackjack stand`` - Du setzt auf deine jetzige Zahl. |
| | ``s!blackjack leave`` - Verlässt die derzeitige Session, wenn du nicht an der Reihe bist. |
| | ``s!blackjack end`` - Beendet die derzeitige Session sofort, falls du der Host bist. |
| Alias | blackjack, jack |
| Verwendungsort | TextChannel |
| Permissions | / |
| Weitere Infos | Die Karte ``ass`` zählt wird hier als ``1`` gezählt. |

