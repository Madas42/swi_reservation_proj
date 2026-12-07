 Oblast                  | AS-IS                          | TO-BE                         | Akce   |
 |-------------------------|--------------------------------|-------------------------------|--------|
| změna Reservation.state | controller + service           | pouze vlastník lifecycle         | CHANGE |
| Notification API        | vendor SDK v aplikační logice | izolováno v integračním prvku | CHANGE |
| perzistenční závislost  | už odpovídá návrhu             | stejné                        | KEEP   |
| pravidlo závislostí     | neověřeno                      | pouze povolené směry          | VERIFY |