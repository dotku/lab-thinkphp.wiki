1. 在一个 Controller 中，如果跨模块 display 之后，下面的模块也会被跨模块处理，而且无法恢复，比如

        public function georesetOp(){
            $this->display('common/head');
            ...
            $this->display('Corn@Index/georeset'); // 这个将无效
            $this->display('Common@common/footer');
        }

2. 在模板引擎设置为 PHP 后，Layout 功能就无法使用了（默认的模板引擎和 Handlebars 之类的都有冲突，因为都是 Mustache 风格的模板模式）

