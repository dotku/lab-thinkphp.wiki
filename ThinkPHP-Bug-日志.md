1. 在一个 Controller 中，如果跨模块 display 之后，下面的模块也会被跨模块处理，而且无法恢复，比如

        public function georesetOp(){
            $this->display('common/head');
            ...
            $this->display('Corn@Index/georeset'); // 这个将无效
            $this->display('Common@common/footer');
        }

2. 在模板引擎设置为 PHP 后，Layout 功能就无法使用了（默认的模板引擎和 Handlebars 之类的都有冲突，因为都是 Mustache 风格的模板模式）
3. 搜索查询的时候，对 serialize 的数据无法判断，比如查询 latLng = 0; 数据中是这样的内容，也被计算在内？！

```
#database
a:2:{s:3:"lat";d:37.780079999999998;s:3:"lng";d:-122.420168;}
```

    #php
    $model_stat = D('stat');
    $map_stat['lat'] = 0;
    $map_stat['lng'] = 0;
    $map_stat['latLng'] = 0;
        
    //$map_stat['city'] = 'san jose';
    $result['count']['total'] = intval($model_stat->count());
    $result['count']['select'] = count($model_stat->where($map_stat)->select());

