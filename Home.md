@model FL.Class.EightTextClass
@{
    ViewBag.Title = "卜卦";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<script type="text/javascript">
    var isMobile = false;
    if (navigator.userAgent.match(/Android/i)
              || navigator.userAgent.match(/webOS/i)
              || navigator.userAgent.match(/iPhone/i)
              || navigator.userAgent.match(/iPad/i)
              || navigator.userAgent.match(/iPod/i)
              || navigator.userAgent.match(/BlackBerry/i)
              || navigator.userAgent.match(/Windows Phone/i)) {
        isMobile = true;
    }

    $(function () {
        //判斷是否來自手機
        if(isMobile)
            $('#hfIsMobile').val('1');
        else
            $('#hfIsMobile').val('0');
        //自動卜卦-卦爻(初爻~上爻)及重設按鈕事件
        $('input[id^="b"]').click(function () {
            var id = $(this).attr('id');
            id = id.substring(1, 2);
            $('input[id^="b"]').hide();
            var num = Math.floor(Math.random() * 4) + 1;
            var filePath = '', iWidth = '', iHeight = '';

            if (isMobile) {
                iWidth = '60px';
                iHeight = '15px';
            } else {
                iWidth = '300px';
                iHeight = '76px';
            }

            if (num == '1') {
                if(isMobile)
                    filePath = '@Url.Content("~/Images/pgm1.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg1.jpg")';
            }
            else if (num == '2') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm2.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg2.jpg")';
            }
            else if (num == '3') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm3.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg3.jpg")';
            }
            else if (num == '4') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm4.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg4.jpg")';
            }

            $('#divImg' + id).css(
                {
                    'background-image': 'url(' + filePath + ')',
                    'background-repeat': 'no-repeat',
                    'width': iWidth,
                    'height': iHeight
                });

            $('#divImgP' + id).css(
                {
                    'background-image': 'url(' + filePath + ')',
                    'background-repeat': 'no-repeat',
                    'width': iWidth,
                    'height': iHeight
                });

            $('#hfdivImg' + id).val(filePath);

            switch (id) {
                case '1': //初爻
                    $('#b2').show();
                    $('#hfYu1').val(num);
                    break;
                case '2': //二爻
                    $('#b3').show();
                    $('#hfYu2').val(num);
                    break;
                case '3': //三爻
                    $('#b4').show();
                    $('#hfYu3').val(num);
                    break;
                case '4': //四爻
                    $('#b5').show();
                    $('#hfYu4').val(num);
                    break;
                case '5': //五爻
                    $('#b6').show();
                    $('#hfYu5').val(num);
                    break;
                case '6': //上爻
                    $('#b7').show();
                    $('#btnSubmit').show();
                    $('#hfYu6').val(num);
                    break;
                case '7':
                    $('input[id^="b"]').hide();
                    $('#b1').show();
                    $('#btnSubmit').hide();
                    RunHide();
                    break;
            }
        });
        //返回手/自動選擇頁按鈕事件
        $('#autoBack, #manualBack').click(function () {
            $('#divFirst, #divYu').show();
            $('#divAuto, #divManual').hide();

            RunHide();
        });
        //自動卜卦按鈕事件
        $('#autoBtn').click(function () {
            $('#divFirst').hide();
            $('#divYu, #divAuto').show();
            $('#lblManual').text('初爻');
            $('#hfIsAuto').val('1');
            $('input[id^="b"]').hide();
            $('#b1').show();
            $('#btnSubmit').hide();
        });
        //手動卜卦按鈕事件
        $('#manualBtn').click(function () {
            $('#divFirst').hide();
            $('#divYu, #divManual').show();
            $('#hfIsAuto').val('0');
            $('#yangBtn, #yangDuBtn, #yinBtn, #yinDuBtn').show();
            $('#btnSubmit2').hide();
            $('#lblManual').text('初爻');
        });
        //手動卜卦-重設按鈕事件
        $('#resetManual').click(function () {
            $('#yangBtn, #yangDuBtn, #yinBtn, #yinDuBtn').show();
            $('#btnSubmit2').hide();
            $('#lblManual').text('初爻');
            RunHide();
        });
        //手動卜卦-陽爻, 陰爻, 陽爻動爻, 陰爻動爻按鈕事件
        $('#yangBtn, #yangDuBtn, #yinBtn, #yinDuBtn').click(function () {
            var currentId = $(this).attr('id');
            var id = GetYuNumer($('#lblManual').text());
            var num = '';

            if (isMobile) {
                iWidth = '60px';
                iHeight = '15px';
            } else {
                iWidth = '300px';
                iHeight = '76px';
            }

            if (currentId == 'yangBtn') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm1.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg1.jpg")';
                num = '1';
            }
            else if (currentId == 'yangDuBtn') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm2.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg2.jpg")';
                num = '2';
            }
            else if (currentId == 'yinBtn') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm3.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg3.jpg")';
                num = '3';
            }
            else if (currentId == 'yinDuBtn') {
                if (isMobile)
                    filePath = '@Url.Content("~/Images/pgm4.jpg")';
                else
                    filePath = '@Url.Content("~/Images/pg4.jpg")';
                num = '4';
            }

            $('#divImg' + id).css(
                {
                    'background-image': 'url(' + filePath + ')',
                    'background-repeat': 'no-repeat',
                    'width': iWidth,
                    'height': iHeight
                });

            $('#divImgP' + id).css(
                {
                    'background-image': 'url(' + filePath + ')',
                    'background-repeat': 'no-repeat',
                    'width': iWidth,
                    'height': iHeight
                });

            $('#hfdivImg' + id).val(filePath);

            switch (id) {
                case '1':
                    $('#hfYu1').val(num);
                    $('#lblManual').text('二爻');
                    break;
                case '2':
                    $('#hfYu2').val(num);
                    $('#lblManual').text('三爻');
                    break;
                case '3':
                    $('#hfYu3').val(num);
                    $('#lblManual').text('四爻');
                    break;
                case '4':
                    $('#hfYu4').val(num);
                    $('#lblManual').text('五爻');
                    break;
                case '5':
                    $('#hfYu5').val(num);
                    $('#lblManual').text('上爻');
                    break;
                case '6':
                    $('#yangBtn, #yangDuBtn, #yinBtn, #yinDuBtn').hide();
                    $('#btnSubmit2').show();
                    $('#hfYu6').val(num);
                    $('#lblManual').text('');
                    break;
            }
        });
    });
    //重設按鈕事件預設設定
    function RunHide() {
        $('#divYu').show();
        $('#divEightText, #divPG').hide();
        $('div[id^="divImg"]').css({ 'background-image': 'none' });
        $('img[id^="toImg"]').css({ 'visibility': 'hidden' });
        $('input[id^="hfYu"]').val('');
        $('#LabelMainPG, #LabelDetailPG').text('');
        $('label[id^="LabelMainNG"]').text('');
        $('label[id^="LabelMainLiuQin"]').text('');
        $('label[id^="LabelDetailNG"]').text('');
        $('label[id^="LabelDetailLiuQin"]').text('');
        $('label[id^="LabelMainLiuShou"]').text('');
        $('label[id^="LabelShiYing"]').text('');
    }
    //手動卜卦-取得爻數
    function GetYuNumer(str) {
        var result = '';
        switch (str) {
            case '初爻':
                result = '1';
                break;
            case '二爻':
                result = '2';
                break;
            case '三爻':
                result = '3';
                break;
            case '四爻':
                result = '4';
                break;
            case '五爻':
                result = '5';
                break;
            case '上爻':
                result = '6';
                break;
        }
        return result;
    }
</script>

@using (Html.BeginForm("Index", "PG", new { }, FormMethod.Post, new { @id = "formPost", @class = "form-horizontal", role = "form" }))
{
    <div id="divPanel1" style="height: 500px;">
        <div class="col-lg-12">
            <div class="" style="margin-top: 55px;">
                <h3 class="page-header" style="margin: 0; margin-top: 10px; margin-bottom: 10px;">卜卦</h3>

                <div id="divFirst">
                    <input type="button" value="自動卜卦" id="autoBtn" class="btn btn-primary" onclick="$('#divAuto').show();" />
                    <input type="button" value="手動卜卦" id="manualBtn" class="btn btn-primary" onclick="$('#divManual').show();" />
                </div>

                <div id="divAuto" style="display:none;">
                    <input type="button" value="初爻" id="b1" class="btn btn-default" />
                    <input type="button" value="二爻" id="b2" class="btn btn-default" style="display: none;" />
                    <input type="button" value="三爻" id="b3" class="btn btn-default" style="display: none;" />
                    <input type="button" value="四爻" id="b4" class="btn btn-default" style="display: none;" />
                    <input type="button" value="五爻" id="b5" class="btn btn-default" style="display: none;" />
                    <input type="button" value="上爻" id="b6" class="btn btn-default" style="display: none;" />
                    <button type="submit" class="btn btn-primary" id="btnSubmit" style="display: none;">送出</button>
                    <input type="button" value="重設" id="b7" class="btn btn-default" style="display: none;" />
                    <input type="button" value="返回手/自動選擇頁" id="autoBack" class="btn btn-default" />
                </div>

                <div id="divManual" style="display:none;">
                    <input type="button" value="陽爻" id="yangBtn" class="btn btn-default" />
                    <input type="button" value="陰爻" id="yinBtn" class="btn btn-default" />
                    <input type="button" value="陽爻動爻" id="yangDuBtn" class="btn btn-default" />
                    <input type="button" value="陰爻動爻"" id="yinDuBtn" class="btn btn-default" />
                    <button type="submit" class="btn btn-primary" id="btnSubmit2" style="display: none;">送出</button>
                    <input type="button" value="重設" id="resetManual" class="btn btn-default" />
                    <input type="button" value="返回手/自動選擇頁" id="manualBack" class="btn btn-default" /><br />
                    <label id="lblManual" style="padding-top:5px;padding-left:3px;font-size:16px;">初爻</label>
                </div>

                <div id="divYu">
                    <br />
                    <table>
                        <tr>
                            <td>
                                <div id="divImgP6" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg6) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg6 + ")" : "none");background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            </td>
                            
                        </tr>
                        <tr>
                            <td>
                                <div id="divImgP5" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg5) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg5 + ")" : "none");background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            </td>
                        </tr>
                        <tr>
                            <td>
                                <div id="divImgP4" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg4) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg4 + ")" : "none");background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            </td>
                        </tr>
                        <tr>
                            <td>
                                <div id="divImgP3" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg3) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg3 + ")" : "none");background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            </td>
                        </tr>
                        <tr>
                            <td>
                                <div id="divImgP2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg2 + ")" : "none");background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            </td>
                        </tr>
                        <tr>
                            <td>
                                <div id="divImgP1" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg1) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg1 + ")" : "none");background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                            </td>
                        </tr>
                    </table>
                </div>
                
                <div id="divEightText" style="display:none;">
                    <h3>四柱</h3>
                    <table class="table" border="1" style="border-color: black;">
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">空<br />亡</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">日<br />沖</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">月<br />破</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">旺<br />相</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">時</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">日</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">月</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">年</h4>
                            </td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.PGKongWang ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.PGRiChong ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.PGYuePo ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.PGWangXiang ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE7 ?? string.Empty) + "<br /><br />" + (Model.LabelE8 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE5 ?? string.Empty) + "<br /><br />" + (Model.LabelE6 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE3 ?? string.Empty) + "<br /><br />" + (Model.LabelE4 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE1 ?? string.Empty) + "<br /><br />" + (Model.LabelE2 ?? string.Empty) + "</label>")
                            </td>
                        </tr>
                    </table>
                </div>
                         
                    <table class="table" border="1" style="border-color: black;display:none;">
                        <tr>
                            <td style="border-color: black;">
                            </td>
                            <td style="border-color: black; text-align: center;"></td>
                            <td style="border-color: black;">
                            </td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                <table>
                                    <tr>
                                        <td style="@(Model.hfIsMobile == "0" ? "" : "height:25px")">
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td style="@(Model.hfIsMobile == "0" ? "" : "height:25px")">
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td style="@(Model.hfIsMobile == "0" ? "" : "height:25px")">
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td style="@(Model.hfIsMobile == "0" ? "" : "height:25px")">
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td style="@(Model.hfIsMobile == "0" ? "" : "height:25px")">
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td style="@(Model.hfIsMobile == "0" ? "" : "height:25px")">
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td></td>
                                    </tr>
                                </table>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                
                                
                                
                                
                                
                                
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <table>
                                    <tr>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                        <td>
                                            <div style="padding-left:5px;">
                                                
                                            </div>
                                        </td>
                                    </tr>
                                </table>
                            </td>
                        </tr>
                    </table>

                <div id="divPG" style="display:none;">
                    <h3>卦身</h3>       
                    <table class="table" border="1" style="border-color: black;">
                        <tr>
                            <td colspan="3" style="border-color: black;">
                                化卦:@Html.Label("LabelDetailPG", !string.IsNullOrEmpty(Model.LabelDetailPG) ? "" + Model.LabelDetailPG : string.Empty, new { @id = "LabelDetailPG", @class = "control-label" })
                            </td>
                            <td  style="border-color: black;border-bottom-color:white;"></td>
                            <td colspan="5" style="border-color: black;">
                                本卦:@Html.Label("LabelMainPG", !string.IsNullOrEmpty(Model.LabelMainPG) ? "" + Model.LabelMainPG : string.Empty, new { @id = "LabelMainPG", @class = "control-label" })
                            </td>
                        </tr>
                        <tr>
                            <td style="padding:0;border-top-color:black;border-left:0;border-right-width: 0px;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg6_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg6_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg6_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg6_2" name="hfdivImg6_2" value="@(Model.hfdivImg6_2 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-color:black;border-left:0;border-right-width: 0px;border-bottom-width:0;vertical-align: middle;">
                                @Html.Label("LabelDetailNG6", (Model.hfYu6 == "2" || Model.hfYu6 == "4") ? Model.LabelDetailNG6 ?? string.Empty : string.Empty, new { @id = "LabelDetailNG6", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-color:black;border-left:0;border-bottom-width: 0;vertical-align: middle;">
                                @Html.Label("LabelDetailLiuQin6", Model.LabelDetailLiuQin6 ?? string.Empty, new { @id = "LabelDetailLiuQin6", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-color:black;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "100px" : "19px");">
                                <img id="toImg6" src="@(Model.hfIsMobile == "1" ? Url.Content("~/Images/tom.jpg") : Url.Content("~/Images/to.jpg"))" style="@(Model.hfYu6 == "2" || Model.hfYu6 == "4" ? "" : "visibility:hidden;") @(Model.hfIsMobile == "0" ? "" : "padding-top:0px;padding-bottom:0px;")" /><br />
                            </td>
                            <td style="padding:0;border-top-color:black;border-left:0;border-right-width: 0px;border-bottom-width:0;vertical-align: middle;text-align:center;">
                                @Html.Label("LabelShiYing6", Model.LabelShiYing6 ?? string.Empty, new { @id = "LabelShiYing6", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-color:black;border-left:0;border-right-width: 0px;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg6" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg6) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg6 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg6" name="hfdivImg6" value="@(Model.hfdivImg6 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-color:black;border-left:0;border-right-width: 0px;border-bottom-width:0;vertical-align: middle;">
                                @Html.Label("LabelMainNG6", Model.LabelMainNG6 ?? string.Empty, new { @id = "LabelMainNG6", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-color:black;border-left:0;border-right-width: 0px;border-bottom-width:0;vertical-align: middle;">
                                @Html.Label("LabelMainLiuQin6", Model.LabelMainLiuQin6 ?? string.Empty, new { @id = "LabelMainLiuQin6", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-color:black;border-left:0;border-bottom-width:0;vertical-align: middle;">
                                @Html.Label("LabelMainLiuShou6", Model.LabelMainLiuShou6 ?? string.Empty, new { @id = "LabelMainLiuShou6", @class = "control-label" })
                            </td>
                        </tr>
                        <tr>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg5_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg5_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg5_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg5_2" name="hfdivImg5_2" value="@(Model.hfdivImg5_2 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelDetailNG5", (Model.hfYu5 == "2" || Model.hfYu5 == "4") ? Model.LabelDetailNG5 ?? string.Empty : string.Empty, new { @id = "LabelDetailNG5", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelDetailLiuQin5", Model.LabelDetailLiuQin5 ?? string.Empty, new { @id = "LabelDetailLiuQin5", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "100px" : "19px");">
                                <img id="toImg5" src="@(Model.hfIsMobile == "1" ? Url.Content("~/Images/tom.jpg") : Url.Content("~/Images/to.jpg"))" style="@(Model.hfYu5 == "2" || Model.hfYu5 == "4" ? "" : "visibility:hidden;") @(Model.hfIsMobile == "0" ? "" : "padding-top:0px;")" /><br />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;text-align:center;">
                                @Html.Label("LabelShiYing5", Model.LabelShiYing5 ?? string.Empty, new { @id = "LabelShiYing5", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg5" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg5) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg5 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg5" name="hfdivImg5" value="@(Model.hfdivImg5 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainNG5", Model.LabelMainNG5 ?? string.Empty, new { @id = "LabelMainNG5", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainLiuQin5", Model.LabelMainLiuQin5 ?? string.Empty, new { @id = "LabelMainLiuQin5", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelMainLiuShou5", Model.LabelMainLiuShou5 ?? string.Empty, new { @id = "LabelMainLiuShou5", @class = "control-label" })
                            </td>
                        </tr>
                        <tr>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg4_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg4_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg4_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg4_2" name="hfdivImg4_2" value="@(Model.hfdivImg4_2 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelDetailNG4", (Model.hfYu4 == "2" || Model.hfYu4 == "4") ? Model.LabelDetailNG4 ?? string.Empty : string.Empty, new { @id = "LabelDetailNG4", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelDetailLiuQin4", Model.LabelDetailLiuQin4 ?? string.Empty, new { @id = "LabelDetailLiuQin4", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "100px" : "19px");">
                                <img id="toImg4" src="@(Model.hfIsMobile == "1" ? Url.Content("~/Images/tom.jpg") : Url.Content("~/Images/to.jpg"))" style="@(Model.hfYu4 == "2" || Model.hfYu4 == "4" ? "" : "visibility:hidden;") @(Model.hfIsMobile == "0" ? "" : "padding-top:0px;")" /><br />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;text-align:center;">
                                @Html.Label("LabelShiYing4", Model.LabelShiYing4 ?? string.Empty, new { @id = "LabelShiYing4", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg4" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg4) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg4 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg4" name="hfdivImg4" value="@(Model.hfdivImg4 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainNG4", Model.LabelMainNG4 ?? string.Empty, new { @id = "LabelMainNG4", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainLiuQin4", Model.LabelMainLiuQin4 ?? string.Empty, new { @id = "LabelMainLiuQin4", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelMainLiuShou4", Model.LabelMainLiuShou4 ?? string.Empty, new { @id = "LabelMainLiuShou4", @class = "control-label" })
                            </td>
                        </tr>
                        <tr>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg3_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg3_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg3_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg3_2" name="hfdivImg3_2" value="@(Model.hfdivImg3_2 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelDetailNG3", (Model.hfYu3 == "2" || Model.hfYu3 == "4") ? Model.LabelDetailNG3 ?? string.Empty : string.Empty, new { @id = "LabelDetailNG3", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelDetailLiuQin3", Model.LabelDetailLiuQin3 ?? string.Empty, new { @id = "LabelDetailLiuQin3", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "100px" : "19px");">
                                <img id="toImg3" src="@(Model.hfIsMobile == "1" ? Url.Content("~/Images/tom.jpg") : Url.Content("~/Images/to.jpg"))" style="@(Model.hfYu3 == "2" || Model.hfYu3 == "4" ? "" : "visibility:hidden;") @(Model.hfIsMobile == "0" ? "" : "padding-top:0px;")" /><br />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;text-align:center;">
                                @Html.Label("LabelShiYing3", Model.LabelShiYing3 ?? string.Empty, new { @id = "LabelShiYing3", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg3" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg3) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg3 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg3" name="hfdivImg3" value="@(Model.hfdivImg3 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainNG3", Model.LabelMainNG3 ?? string.Empty, new { @id = "LabelMainNG3", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainLiuQin3", Model.LabelMainLiuQin3 ?? string.Empty, new { @id = "LabelMainLiuQin3", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelMainLiuShou3", Model.LabelMainLiuShou3 ?? string.Empty, new { @id = "LabelMainLiuShou3", @class = "control-label" })
                            </td>
                        </tr>
                        <tr>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg2_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg2_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg2_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg2_2" name="hfdivImg2_2" value="@(Model.hfdivImg2_2 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelDetailNG2", (Model.hfYu2 == "2" || Model.hfYu2 == "4") ? Model.LabelDetailNG2 ?? string.Empty : string.Empty, new { @id = "LabelDetailNG2", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelDetailLiuQin2", Model.LabelDetailLiuQin2 ?? string.Empty, new { @id = "LabelDetailLiuQin2", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "100px" : "19px");">
                                <img id="toImg2" src="@(Model.hfIsMobile == "1" ? Url.Content("~/Images/tom.jpg") : Url.Content("~/Images/to.jpg"))" style="@(Model.hfYu2 == "2" || Model.hfYu2 == "4" ? "" : "visibility:hidden;") @(Model.hfIsMobile == "0" ? "" : "padding-top:0px;")" /><br />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;text-align:center;">
                                @Html.Label("LabelShiYing2", Model.LabelShiYing2 ?? string.Empty, new { @id = "LabelShiYing2", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg2" name="hfdivImg2" value="@(Model.hfdivImg2 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainNG2", Model.LabelMainNG2 ?? string.Empty, new { @id = "LabelMainNG2", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainLiuQin2", Model.LabelMainLiuQin2 ?? string.Empty, new { @id = "LabelMainLiuQin2", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelMainLiuShou2", Model.LabelMainLiuShou2 ?? string.Empty, new { @id = "LabelMainLiuShou2", @class = "control-label" })
                            </td>
                        </tr>
                        <tr>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg1_2" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg1_2) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg1_2 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg1_2" name="hfdivImg1_2" value="@(Model.hfdivImg1_2 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelDetailNG1", (Model.hfYu1 == "2" || Model.hfYu1 == "4") ? Model.LabelDetailNG1 ?? string.Empty : string.Empty, new { @id = "LabelDetailNG1", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelDetailLiuQin1", Model.LabelDetailLiuQin1 ?? string.Empty, new { @id = "LabelDetailLiuQin1", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;width:@(Model.hfIsMobile == "0" ? "100px" : "19px");">
                                <img id="toImg1" src="@(Model.hfIsMobile == "1" ? Url.Content("~/Images/tom.jpg") : Url.Content("~/Images/to.jpg"))" style="@(Model.hfYu1 == "2" || Model.hfYu1 == "4" ? "" : "visibility:hidden;") @(Model.hfIsMobile == "0" ? "" : "padding-top:0px;")" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;text-align:center;">
                                @Html.Label("LabelShiYing1", Model.LabelShiYing1 ?? string.Empty, new { @id = "LabelShiYing1", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");">
                                <div id="divImg1" style="background-image:@(!string.IsNullOrEmpty(Model.hfdivImg1) ? "url(" + Request.Url.AbsoluteUri.Replace(Request.Url.AbsolutePath, "") + Model.hfdivImg1 + ")" : "none" );background-repeat:no-repeat;width:@(Model.hfIsMobile == "0" ? "300px" : "60px");height:@(Model.hfIsMobile == "0" ? "76px" : "15px")"></div>
                                <input type="hidden" id="hfdivImg1" name="hfdivImg1" value="@(Model.hfdivImg1 ?? string.Empty)" />
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainNG1", Model.LabelMainNG1 ?? string.Empty, new { @id = "LabelMainNG1", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;border-right-width: 0px;vertical-align: middle;">
                                @Html.Label("LabelMainLiuQin1", Model.LabelMainLiuQin1 ?? string.Empty, new { @id = "LabelMainLiuQin1", @class = "control-label" })
                            </td>
                            <td style="padding:0;border-top-width:0;border-bottom-width:0;border-left:0;vertical-align: middle;">
                                @Html.Label("LabelMainLiuShou1", Model.LabelMainLiuShou1 ?? string.Empty, new { @id = "LabelMainLiuShou1", @class = "control-label" })
                            </td>
                        </tr>
                    </table>
                </div>

                <input type="hidden" id="hfYu1" name="hfYu1" />
                <input type="hidden" id="hfYu2" name="hfYu2" />
                <input type="hidden" id="hfYu3" name="hfYu3" />
                <input type="hidden" id="hfYu4" name="hfYu4" />
                <input type="hidden" id="hfYu5" name="hfYu5" />
                <input type="hidden" id="hfYu6" name="hfYu6" />
            </div>
        </div>
    </div>
    <input type="hidden" id="hfIsMobile" name="hfIsMobile" />
    <input type="hidden" id="hfIsAuto" name="hfIsAuto" />
}
@Html.Raw(ViewBag.message1)
<br /><br /><br /> <br /><br /><br /><br /> 
@if (Model.hfIsMobile == "0")
{
   <br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />
}