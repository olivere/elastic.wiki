old eg is fail about upsert

func (s *SearchIndex) UpdateScript(id string,Body interface{}) (string, error) {
	res, err := db.Esclient.Update().
		Index(s.Indexname).Type(s.Mapname).Id(id).
		Script(elastic.NewScript("ctx._source.age += params.num").Param("num",1)).
		Upsert(Body).
		Do(context.Background())
	return res.Id, err
}