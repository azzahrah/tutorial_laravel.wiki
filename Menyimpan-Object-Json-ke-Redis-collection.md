semisa kita mempunya object kota seperti berikut:

```
$kota =array("id"=>1,"kota"=>"Surabaya");

```

kita load data dari mysql ke php object dan simpan ke redis

```

        $kotakota = DB::table("kotakota")
            ->get();
        
       foreach($kotakota as $key => $val){
            Redis::rpush('kota', json_encode($val));
       }
```

load dari redis ke php object array

```
  $arr = Redis::lrange("kota", 0, -1);
        $kotas=array();
        foreach($arr as $kota){
            $obj=json_decode($kota);
            //dd($obj->kota);
            array_push($kotas,$obj);
        }
      
        $resellers=DB::table('view_user')
        ->where("level_id","=",4)
        ->get();
        return view("admin.user",["resellers"=>$resellers,"kotas"=>$kotas]);
```

terima di blade
```
<select name="login" class="easyui-combobox"
                                    data-options="valueField:'id',textField:'kota'">
                                    @foreach ($kotas as $key=>$kota)
                                        <option value="{{ $kota->id }}">{{ $kota->kota; }}</option>
                                    @endforeach
                                </select>
```
