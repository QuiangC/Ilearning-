// ==UserScript==
// @name         下载iLearning课件
// @namespace    http://tampermonkey.net/
// @version      2025-12-15
// @description  try to take over the world!
// @author       Doo YY（d00615252)
// @match        https://ilearning.huawei.com/course/*/*
// @icon         https://www.google.com/s2/favicons?sz=64&domain=tampermonkey.net
// @grant        none
// @require https://raw.githubusercontent.com/eligrey/FileSaver.js/refs/heads/master/dist/FileSaver.min.js
// @require https://raw.githubusercontent.com/Stuk/jszip/refs/heads/main/dist/jszip.min.js
// @run-at      document-end
// @noframes 

// ==/UserScript==

(function() {
    'use strict';
	console.log("下载iLearning课件脚本启动");
	addBottom();

	/**
	 * 给iLearning添加下载按钮
	 */
	function addBottom(){
		// 1. 创建按钮元素
		const _my_button = document.createElement('button');

		// 2. 设置按钮内容
		_my_button.textContent = '>> 下载课件 <<';

		// 3. 设置按钮样式（关键：固定定位+居中）
	    _my_button.style.position = 'fixed';       // 固定定位（不随滚动移动）
	    _my_button.style.top = '20px';              // 距离顶部20px
	    _my_button.style.left = '50%';              // 水平居中基准点
	    _my_button.style.transform = 'translateX(-50%)'; // 精确居中
	    _my_button.style.zIndex = '1000';           // 确保在最顶层

	    // 4. 添加美化样式
		_my_button.style.width = '200px';   // 设置按钮宽度
		_my_button.style.height = '50px';   // 设置按钮高度
	    _my_button.style.padding = '12px 24px';
	    _my_button.style.backgroundColor = '#4CAF50';
	    _my_button.style.color = 'white';
	    _my_button.style.border = 'none';
	    _my_button.style.borderRadius = '4px';
	    _my_button.style.fontSize = '20px';
		_my_button.style.fontWeight = 'bold';
	    _my_button.style.cursor = 'pointer';
	    _my_button.style.boxShadow = '0 2px 5px rgba(0,0,0,0.2)';

	    // 5. 添加悬停效果
	    _my_button.onmouseover = () => {
	        _my_button.style.backgroundColor = '#45a049';
	    };
	    _my_button.onmouseout = () => {
	        _my_button.style.backgroundColor = '#4CAF50';
	    };

		_my_button.onclick = () => {
			// 重要提醒：ilearning课件页面中，课件的Blob对象标签，如果ilearning页面有变化，请修改下面代码。
			let urls = document.querySelectorAll("img.el-image__inner");
            let zipFileName = (document.title.length > 0 ? document.title : 'Default-svg-filename') ;
			console.log('下载文件',zipFileName,',页面数量：', urls.length);
			downloadFilesAsZip(urls, zipFileName );
		};
		document.body.appendChild(_my_button);
	}

    async function downloadFilesAsZip(fileUrls, zipFileName) {
        const zip = new JSZip();

        for (let i=0; i < fileUrls.length; i++){
			let href= fileUrls[i].src;
			console.log(i," 开始加载：",href);
            const response = await fetch(href);
            const blob = await response.blob();
            // 按页面序号，设置每个svg页面的名称
            const filename = "svg/page-" + (i+1) +".svg";
            zip.file(filename, blob);
        }
		// 添加index.html页，将所以svg页，通过<object>标签合并到一个网页中，方便查看。
		var _html_ = "<!DOCTYPE html><html lang=\"zh-CN\"><head><meta charset=\"UTF-8\" /><title>"+zipFileName+"</title></head><body>";
		for (let i=0; i < fileUrls.length;i++) {
			_html_ += "<object data=\"./svg/page-" + i + ".svg\" type=\"image/svg+xml\"></object>";
		}
		_html_ +=  "</body></html>";
		console.debug('已生成index.html: ', _html_);
		zip.file('index.html',_html_)
		// 压缩、下载并保存文件
        zip.generateAsync({ type: "blob" })
           .then(function(content) {
			   // 使用FileSaver.js下载
               saveAs(content, zipFileName + '.zip');
           });
    }
})();
