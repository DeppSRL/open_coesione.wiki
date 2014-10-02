Leggere lo slug dalla URL

    # cambio del titolo
    p = Progetto.objects.get(slug='1to50987')
    p.titolo_progetto
    p.titolo_progetto = u'Modificare il titolo, inserendo *individuo*'
    p.save()

    # indicizzazione
    from progetti.search_indexes import ProgettoIndex
    index = ProgettoIndex(Progetto)
    index.update_object(p)
