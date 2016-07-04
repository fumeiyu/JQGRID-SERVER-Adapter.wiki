JQGRID 服务器端使用方式

1.搜索调用

            Common.UI.JQGrid.JqGridSearch<CompanyEmailList> serach = new Common.UI.JQGrid.JqGridSearch<CompanyEmailList>(System.Web.HttpContext.Current.Request);
            SuccessGridResult(serach.Search());
1.1 搜索调用，默认有筛选

     ICriterion ic = Expression.Eq("StatusId",0);
            Common.UI.JQGrid.JqGridSearch<UserList> serach = new Common.UI.JQGrid.JqGridSearch<UserList>(System.Web.HttpContext.Current.Request,ic);
            SuccessGridResult(serach.Search());

2.后台操作 -在添加前执行userbeforeAdd方法

     Action<UserList> fi = new Action<UserList>(userbeforeAdd);

                    var A = new Common.UI.JQGrid.JGOperItem<UserList>(context.Request, fi, null, null);

                    if (A.DoDataAction())

                    {
                        SuccessResut("操作成功");

                    }
                    else
                        FailResut("操作失败");

   void userbeforeAdd(UserList u) {

            u.Password = "111111";

            u.CreateDate = DateTime.Now;u.ModifyDate = DateTime.Now;

        }
