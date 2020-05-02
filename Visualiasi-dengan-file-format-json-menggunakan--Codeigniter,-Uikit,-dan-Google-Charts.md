Untuk clonning bisa diakses melalui [link cloning](https://github.com/GawaUntung/tugasvisual.git) (klik)

![hasil](https://user-images.githubusercontent.com/64686825/80866742-97fd7f80-8cba-11ea-8367-849c2eb21c5d.png)


Langkah awal yang kita lakukan adalah menginstall XAMP tentunya
setelah itu baru install Codeigniter, Uikit, dan Google Charts


### Instalasi Codeigniter
Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:

Unduh file master Codeigniter v3.x.x
Extrak file CI dan letakkan folder CI pada folder htdocs Xampp. 
Nama folder yang kita gunakan adalah visin-gcharts.
Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.
![ci](https://user-images.githubusercontent.com/64686825/80866679-39d09c80-8cba-11ea-91a8-3102a75bb3e6.png)


### ## Instalasi Uikit
Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder vendor/uikit/.
Buka file application/config/autoload.php dan cari baris kode $autoload['helper']=array(). Update menjadi $autoload['helper']=array('url') agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url().

Buat file application/views/visin.php dan isi dengan kode berikut;

> <?php
> defined('BASEPATH') OR exit('No direct script access allowed');
> ?><!DOCTYPE html>
> <html lang="en">
> <head>
> <meta charset="utf-8">
> <title>Visin Google Charts</title>
> <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
> </head>
> <body>
> <div class="uk-flex uk-flex-column uk-flex-middle uk-flex-center uk-height-viewport" style="background-color:#ccc; height:300px;">
> <span>Hello</span>  
> <div uk-spinner></div>
> </div>
> <script src="<?php echo base_url('vendor/uikit/js/'); ?>uikit.js"></script>
> </body>
> </html>


Buat file application/controllers/Visin.php dan isi dengan kode dibawah ini. Fungsi $this->load->view('visin'); akan menampilkan view ke file views/visin.php.
> <?php
> defined('BASEPATH') OR exit('No direct script access allowed');
> class Visin extends CI_Controller {
> public function index()
> {
> 	$this->load->view('visin');
> }
> }
Update file application/config/routes.php. Cari baris kode yang berisi $route['default_controller'] = 'welcome'; dan ganti menjadi $route['default_controller'] = 'visin';. Ini akan membuat default controller mengarah ke Visin.php sehingga saat diakses melalui browser localhost/visin-gcharts maka akan mengarah ke halaman visin.
Yeah! Uikit sudah berhasil dipasang di Codeigniter. Kode pada langkah 4 akan membuat spinner yang berada di tengah halaman.

![insatll uiikit](https://user-images.githubusercontent.com/64686825/80866817-0b9f8c80-8cbb-11ea-852e-442b96db141e.png)

### Instalasi Google Charts
Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. Ikuti langkah berikut untuk memasang Google Charts kedalam Codeigniter.

Lampirkan tautan librari Javascript pada elemen head. Update file application/views/visin.php:
> ...
> <head>
> <meta charset="utf-8">
> <title>Visin Google Charts</title>
> <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
> <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>    
> </head>
> ...
Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter. Update file application/views/visin.php
> <?php
> defined('BASEPATH') OR exit('No direct script access allowed');
> ?><!DOCTYPE html>
> <html lang="en">
> <head>
> <meta charset="utf-8">
> <title>Visin Google Charts</title>
> <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
> <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
> <script type="text/javascript">
>   // Mengambil API visualisasi.
>   google.charts.load('current', {'packages':['corechart']});
>   // Memanggil fungsi drawChart()
>   google.charts.setOnLoadCallback(drawChart);
>   // Menentukan data yang akan ditampilkan
>   function drawChart() {
>     // Membuat data tabel
>     var data = new google.visualization.DataTable();
>     data.addColumn('string', 'Topping');
>     data.addColumn('number', 'Slices');
>     data.addRows([
>       ['Mushrooms', 3],
>       ['Onions', 1],
>       ['Olives', 1],
>       ['Zucchini', 1],
>       ['Pepperoni', 2]
>     ]);
>     // Tentukan pengaturan chart
>     var options = {'title':'How Much Pizza I Ate Last Night',
>                    'width':400,
>                    'height':300};
>     // Gambar chart kedalam elemen dengan id 'diagram-pie' yang ada dalam body
>     var chart = new google.visualization.PieChart(document.getElementById('diagram-pie'));
>     chart.draw(data, options);
>   }
> </script>   
> </head>
> <body>
> <div class="uk-flex uk-flex-column uk-flex-middle uk-flex-center uk-height-viewport" style="background-color:#ccc; height:300px;">
> <div id="diagram-pie"></div>
> </div>
> <script src="<?php echo base_url('vendor/uikit/js/'); ?>uikit.js"></script>
> </body>
> </html>
Akses melalui localhost/visin-gcharts. Yups! Visualisasi pertama kita berhasil ditampilkan.

![googlechorer](https://user-images.githubusercontent.com/64686825/80866836-2a058800-8cbb-11ea-8528-ea24783464c8.png)


### Menyiapkan Data dalam File JSON
Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data tersebut di repostori Github. Untuk menggunakan file JSON tersebut pada project Codeigniter, buat folder pada proyek Codeigniter visin-gcharts/assets dan letakkan file json di dalamnya.

Membaca File JSON
Update file application/controllers/Visin.php menjadi seperti berikut ini:

> <?php
> defined('BASEPATH') OR exit('No direct script access allowed');
> class Visin extends CI_Controller {
> 	public function index()
> 	{
>         $dataUrl=base_url('assets/data_row.json');
>         $data=file_get_contents($dataUrl);
>         echo $data;
>         //$this->load->view('visin');
>     }
>     
> }
***

Untuk sementara kode $this->load->view('visin'); dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi file_get_contens(). Buka browser utuk memastikan file berhasil terbaca.

![cek file json](https://user-images.githubusercontent.com/64686825/80866885-6c2ec980-8cbb-11ea-8e5b-ef7cfe9b7885.png)

### Menentukan Layout Visualisasi
Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi. Kita akan menentukan 5 grafik tersebut dalam layout berikut:



Nomer pada layout tersebut mendandakan nomer visualisasi untuk problem statemen terkait. Kita perlu menyusun layout dalam Codeigniter yang kita buat. Update file visin.php menjadi seperti kode berikut:

> <nav class="uk-navbar-container uk-margin" uk-navbar>
>     <div class="uk-navbar-left">
>         <a class="uk-navbar-item uk-logo" href="#">Analisis Penjualan</a>
>     </div>
> </nav>
> <div class="uk-container">
>     <div class="uk-child-width-1-2@s" uk-grid uk-height-match="target: > div > .uk-card">    
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Penjualan Berdasarkan Region</h3>
>                 <div id="region" style="height:350px;"></div>
>             </div>
>         </div>
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Hasil Penjualan Oleh Sales</h3>
>                 <div id="sales" style="height:350px;"></div>
>             </div>
>         </div>
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Produk Terlaris</h3>
>                 <div id="produk" style="height:350px;"></div>
>             </div>
>         </div>
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Penjualan Bulanan</h3>
>                 <div id="bulanan" style="height:350px;"></div>
>             </div>
>         </div>
>     </div>
> </div>

Lalu untuk hasil masukan codingan berikut pada view visin.php

> <?php
> defined('BASEPATH') OR exit('No direct script access allowed');
> ?><!DOCTYPE html>
> <html lang="en">
> <head>
> <meta charset="utf-8">
> <title>Visin Google Charts</title>
> <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
> <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>

> <script type="text/javascript">
>     // Mengambil API visualisasi.
>     google.charts.load('current', {'packages':['corechart']});
>     //mengambil data dari variabel PHP
>     var region=[];
>     region['dataStr'] = '<?php echo $region;?>';        
>     region['dataArray'] = JSON.parse(region['dataStr']);   
>     //menggambar grafik
>     google.charts.setOnLoadCallback(function(){
>         drawChart(region['dataArray'], 'pie','region');       
>     });

>     //sales
>     var sales=[];
>     sales['dataStr'] = '<?php echo $sales;?>';        
>     sales['dataArray'] = JSON.parse(sales['dataStr']);
>     google.charts.setOnLoadCallback(function(){
>        drawChart(region['dataArray'], 'pie','region');
>        drawChart(sales['dataArray'],'bar','sales');        
>     });


>     //produk
>     var produk=[];
> produk['dataStr'] = '<?php echo $produk;?>';        
> produk['dataArray'] = JSON.parse(produk['dataStr']);    
> //menggambar grafik
> google.charts.setOnLoadCallback(function(){
>     drawChart(region['dataArray'], 'pie','region');
>     drawChart(sales['dataArray'],'bar','sales');
>     drawChart(produk['dataArray'],'bar','produk');        
>     });

>     //bulanan
> var bulanan=[];
> bulanan['dataStr'] = '<?php echo $bulanan;?>';        
> bulanan['dataArray'] = JSON.parse(bulanan['dataStr']);
> //menggambar grafik
> google.charts.setOnLoadCallback(function(){
>     drawChart(region['dataArray'], 'pie','region');
>     drawChart(sales['dataArray'],'bar','sales');
>     drawChart(produk['dataArray'],'bar','produk');
>     drawChart(bulanan['dataArray'],'bar','bulanan');
> });


>     // Menentukan data yang akan ditampilkan
>     function drawChart(dataArray,type,container) {
>         // Membuat data tabel yang sesuai dengan format google chart dari sumber data array javascript
>         var data = new google.visualization.arrayToDataTable(dataArray,false);      
>         // Tentukan pengaturan chart
>         var options = {
>             legend:'bottom',            
>             titlePosition:'none',
>             titleTextStyle:{fontSize:18},
>             chartArea:{width:'80%',height:'70%'}                      
>             };
>         if(type == 'pie')
>         {
>             var chart = new google.visualization.PieChart(document.getElementById(container));
>         }
>         if(type == 'column')
>         {
>             var chart = new google.visualization.ColumnChart(document.getElementById(container));
>         }
>         if(type == 'bar')
>         {
>             var chart = new google.visualization.BarChart(document.getElementById(container));
>         }
>         chart.draw(data, options);
>     }
> </script>
> </head>
> <body>
> <nav class="uk-navbar-container uk-margin" uk-navbar>
>     <div class="uk-navbar-left">
>         <a class="uk-navbar-item uk-logo" href="#">Analisis Penjualan</a>
>     </div>
> </nav>
> <div class="uk-container">
>     <div class="uk-child-width-1-2@s" uk-grid uk-height-match="target: > div > .uk-card">    
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Penjualan Berdasarkan Region</h3>
>                 <div id="region" style="height:350px;"></div>
>             </div>
>         </div>
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Hasil Penjualan Oleh Sales</h3>
>                 <div id="sales" style="height:350px;"></div>
>             </div>
>         </div>
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Produk Terlaris</h3>
>                 <div id="produk" style="height:350px;"></div>
>             </div>
>         </div>
>         <div>
>             <div class="uk-card uk-card-default uk-card-small uk-card-body" >
>                 <h3 class="uk-card-title">Penjualan Bulanan</h3>
>                 <div id="bulanan" style="height:350px;"></div>
>             </div>
>         </div>
>     </div>
> </div>
> <script src="<?php echo base_url('vendor/uikit/js/'); ?>uikit.js"></script>
> </body>
> </html>


dan control visin.php dengan codingan

> <?php
> defined('BASEPATH') OR exit('No direct script access allowed');
> class Visin extends CI_Controller {
>     public function index()
>     {
>         $dataUrl=base_url('assets/sales.json');
>         $dataStringJson=file_get_contents($dataUrl);
>         $dataJson=json_decode($dataStringJson);
>         //mengambil data row
>         $data=$dataJson[2]->data;
>         //memanggil fungsi region()
>         $output['region']=$this->region($data);
>         //memanggil fungsi sales()
>         $output['sales']=$this->sales($data);
>         //mengirim variabel $output ke view      
>         $output['produk']=$this->produk($data);
>         //mengirim variabel $output ke view      
>         $output['bulanan']=$this->bulanan($data);
>         //mengirim variabel $output ke view      
>         $this->load->view('visin',$output);
>         //echo json_encode($output['bulanan']);
>     }
>     function region($data)
>     {
>         $result=array();
>         foreach($data as $row)
>         {
>             if(isset($result[$row->Region]) == false)
>             {
>                 $result[$row->Region]=$row->Units;
>             }else{
>                 $units=$result[$row->Region];
>                 $result[$row->Region]=$units + $row->Units;
>             }
>         };
>         //konversi dalam format tabulasi
>         $keys=array_keys($result);
>         $tabs=[['Region','Units']];
>         foreach($keys as $row)
>         {
>             $dt=[$row,$result[$row]];
>             array_push($tabs,$dt);
>         }
>         return json_encode($tabs);
>     }

>     function sales($data)
>     {
>         $result=array();
>         foreach($data as $row)
>         {
>             if(isset($result[$row->Rep]) == false)
>             {
>                 $result[$row->Rep]=$row->Units;
>             }else{
>                 $units=$result[$row->Rep];
>                 $result[$row->Rep]=$units + $row->Units;
>             }
>         };
>         //sorting data berdasarkan value array secara menurun
>         arsort($result);
>         //konversi dalam format tabulasi
>         $keys=array_keys($result);
>         $tabs=[['Sales','Units']];
>         foreach($keys as $row)
>         {
>             $dt=[$row,$result[$row]];
>             array_push($tabs,$dt);
>         }
>         return json_encode($tabs);
>     }


>         // produk
>     function produk($data)
>     {
>         $result=array();
>         foreach($data as $row)
>         {
>             if(isset($result[$row->Item]) == false)
>             {
>                 $result[$row->Item]=$row->Units;
>             }else{
>                 $units=$result[$row->Item];
>                 $result[$row->Item]=$units + $row->Units;
>             }
>         };
>         //sorting data berdasarkan value array secara menurun
>         arsort($result);
>         //konversi dalam format tabulasi
>         $keys=array_keys($result);
>         $tabs=[['Produk','Units']];
>         foreach($keys as $row)
>         {
>             $dt=[$row,$result[$row]];
>             array_push($tabs,$dt);
>         }
>         return json_encode($tabs);
>     }

>     function bulanan($data)
> {
>     $result=array();
>     foreach($data as $row)
>     {
>             //mengambil data tanggal
>         $time=strtotime($row->OrderDate);
>         $bulan=date('n',$time);
>         $tahun=date('Y',$time);     
>         if(isset($result[$tahun]) == false)
>         {
>             $result[$tahun][$bulan]=$row->Units;                
>         }else{
>             if(isset($result[$tahun][$bulan]) == false)
>             {
>                 $result[$tahun][$bulan]=(int)$row->Units;
>             }else{
>                 $result[$tahun][$bulan]=$result[$tahun][$bulan]+ (int) $row->Units;
>             }
>         }
>     }; 
>     //mengkonversi index data $result kedalam array  
>     $keys=array_keys($result);
>     //membuat data inisial
>     $tabs=[['Bulan']];
>     //menambahkan header data sesuai dengan tahun yang ditemukan
>     foreach($keys as $row)
>     {
>         array_push($tabs[0],(string)$row);
>     }
>     //membuat data bulan dalam satu tahun
>     $bulan=['Jan','Feb','Mar','Apr','Mei','Jun','Jul','Agu','Sep','Okt','Nop','Des'];
>     //memasukkan data penjualan bulanan kedalam tabulasi
>     for($i=1; $i<=12; $i++)
>     {
>         $dt=[$bulan[$i-1]];
>         foreach($keys as $row)
>         {
>             array_push($dt,(int)$result[$row][$i]);
>         }
>         array_push($tabs,$dt);
>     }
>     return json_encode($tabs);   
> }
> }



hasilnya akan berupa

![hasil](https://user-images.githubusercontent.com/64686825/80866986-e8c1a800-8cbb-11ea-9159-612b660ab07f.png)
