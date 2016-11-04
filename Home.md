Welcome to the DoDataTableView wiki!
# 企业表格组件
## 支持设置标头及样式
## 支持cell的样式
# 使用如下
#pragma mark - 代理方法
- (void)form:(DoDataTableView *)formScrollView didSelectCellAtIndexPath:(DoIndexPath *)indexPath
{
    [self fireEvent:@"touch" withParma:indexPath];
}
- (void)form:(DoDataTableView *)formScrollView didSelectSessionAtIndexPath:(DoIndexPath *)indexPath
{
    [self fireEvent:@"touch" withParma:indexPath];
}
- (void)form:(DoDataTableView *)formScrollView didLongTouchCellAtIndexPath:(DoIndexPath *)indexPath
{
    [self fireEvent:@"longTouch" withParma:indexPath];
}
#pragma mark - 数据源方法 FDoDataTableViewDataSource
- (NSInteger)numberOfColumn:(DoDataTableView *)formScrollView
{
    if (_headerDataArray) {
        return _headerDataArray.count;
    }
    else
    {
        return  ((NSArray *)[_rowDataArray objectAtIndex:0]).count;
    }
}
- (NSInteger)numberOfSection:(DoDataTableView *)formScrollView
{
    return _rowDataArray.count;
}
//冻结列
-(NSInteger)numberOfFreezeColumn:(DoDataTableView *)formScrollView
{
    return 2;
}
- (CGFloat)form:(DoDataTableView *)formScrollView heightForRowAtSection:(NSInteger)section
{
    return _rowStyle.height;
}
- (CGFloat)form:(DoDataTableView *)formScrollView widthForColumnAtColumn:(NSInteger)column
{
    CGFloat width;
    if (_headerStyle.widthArray.count > 1) {
        width = [[_headerStyle.widthArray objectAtIndex:column] floatValue];
    }
    else
    {
        width = [[_headerStyle.widthArray firstObject] floatValue];
    }
    return width;
}
- (DoColumnHeaderStyle *)styleForFormScrollView
{
    return _headerStyle;
}
- (DoFormLeftTopView *)form:(DoDataTableView *)formScrollView columnLeftTopAtColumn:(NSInteger)column
{
    if (_headerDataArray.count <=0) {
        return nil;
    }
    NSString *content = [_headerDataArray objectAtIndex:column];
    DoFormLeftTopView *leftTopView = [[DoFormLeftTopView alloc]init];
    [leftTopView setContent:content withHeaderStyle:_headerStyle];
    return leftTopView;
}

- (DoFormColumnHeaderView *)form:(DoDataTableView *)formScrollView columnHeaderAtColumn:(NSInteger)column
{
    DoFormColumnHeaderView *header = [formScrollView dequeueReusableColumnWithIdentifier:@"Column"];
    if (!header) {
        header = [[DoFormColumnHeaderView alloc]initWithIdentifier:@"Column"];
    }
    NSString *content = [_headerDataArray objectAtIndex:column];
    [header setColumn:column];
    if (!content) {//headerData没有调用
        content = @"";
    }
    [header setContent:content withHeaderStyle:_headerStyle];
    return header;
}

- (DoFormSectionHeaderView *)form:(DoDataTableView *)formScrollView sectionHeaderAtIndexPath:(DoIndexPath *)indexPath;
{
    DoFormSectionHeaderView *header = [formScrollView dequeueReusableSectionWithIdentifier:@"Section"];
    if (!header) {
        header = [[DoFormSectionHeaderView alloc]initWithIdentifier:@"Section"];
    }
    NSString *content = [[_rowDataArray objectAtIndex:indexPath.section] objectAtIndex:indexPath.column];
    [header setIndexPath:indexPath];
    [header setSection:indexPath.section];
    [header setContent:content withHeaderStyle:_rowStyle];
    return header;
}
- (DoFormCell *)form:(DoDataTableView *)formScrollView cellForColumnAtIndexPath:(DoIndexPath *)indexPath
{
    DoFormCell *cell = [formScrollView dequeueReusableCellWithIdentifier:@"Cell"];
    if (!cell) {
        cell = [[DoFormCell alloc]initWithIdentifier:@"Cell"];
    }
    NSString *content = [[_rowDataArray objectAtIndex:indexPath.section] objectAtIndex:indexPath.column];
    [cell setIndexPath:indexPath];
    [cell setContent:content withHeaderStyle:_rowStyle];
    return cell;
}
