sebelum menggunakan redis di laravel, perlu dilakukan setup atau install module di laravel, masuk ke folder project, kemudian ketikkan

```
composer require predis/predis
```
perintah diatas adalah untuk menginstall module predis, module predis ini akan digunakan untuk koneksi dari laravel ke server redis

**Setup file config/database.php**
ubah phpredis
```
'client' => env('REDIS_CLIENT', 'phpredis'),
```
menjadi predis
```
'client' => env('REDIS_CLIENT', 'predis'),
```
jika server redis diluar komputer yang saat ini digunakan, dan juga memiliki password maka sesuaikan

```
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'default' => [
        'scheme' => 'tls',
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'password' => env('REDIS_PASSWORD', null),
        'port' => env('REDIS_PORT', 6379),
        'database' => env('REDIS_DB', 0),
    ],

],
```
setting diatas sudah cukup, saatnya kita ujicoba

** Ujicoba koneksi redis**

buat seeder untuk inisialisasi data ke server redis

```
php artisan make:seeder seeder_data_kota
``

kemudian edit file seeder_data_kota.php di folder app/database/seeder/seeder_data_kota
tambahkan 
```
 public function run()
    {
    
        $values = Redis::rpush('kota', "Surabaya");
        $values = Redis::rpush('kota', "Sidoarjo");
        $values = Redis::rpush('kota', "Gresik");
        $values = Redis::rpush('kota', "Malang");
        $values = Redis::rpush('kota', "Magetan");
        $values = Redis::rpush('kota', "Madiun");
        $values = Redis::rpush('kota', "Madura");
        $values = Redis::rpush('kota', "Mojokerto");   
    }
```

kemudian kita buat controller
```
php artisan make:controller KotaController
```

tambahkan ke file KotaController.php

```
 public function getkota()
    {
        $kotas = Redis::lrange("kota", 0, -1);
        return response()->json(["kota" => $kotas]);
    }
```