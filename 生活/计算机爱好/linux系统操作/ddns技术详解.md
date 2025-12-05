#ddns
ddns主要是周期性更新dns服务器上域名和IP的映射关系。所以需要服务器本身主动发起连接来告诉dns服务器，我的IP是否更改了，是否需要更改dns映射。

由于我使用的域名www.psz.world是在阿里云注册的，所以我的dns映射也是在阿里云的服务器配置的。我有两种方法来配置我的dns映射。
1. web界面登录并且自己手动更改，通过web界面的方式
2. 通过阿里云对外提供的网络API的形式来更改dns映射，这就需要先制作通行密钥来获取权限，然后才能更改。其实和web登录一样，你肯定得先保证是域名的主人才有权限更改，不然什么阿猫阿狗都来改不是乱套了。
既然我是用脚本的方式来完成这个任务，当然我需要使用第二种方式来实现。我参考网络上的代码自己实现了使用python代码通过网络API更改域名与IP的dns映射的功能。
以下是python代码：
```

import requests
import time
import os
from urllib.request import urlopen
import json
from aliyunsdkcore.client import AcsClient
from aliyunsdkcore.acs_exception.exceptions import ClientException
from aliyunsdkcore.acs_exception.exceptions import ServerException
from aliyunsdkalidns.request.v20150109.DescribeSubDomainRecordsRequest import DescribeSubDomainRecordsRequest
from aliyunsdkalidns.request.v20150109.DescribeDomainRecordsRequest import DescribeDomainRecordsRequest

def main():
    print(f"{time.ctime()}: 開始運行 DDNS 腳本")
    start_time = time.time()

    ipv4_flag = 1
    ipv6_flag = 0
    accessKeyId = os.getenv("ACCESS_KEY_ID")
    accessSecret = os.getenv("ACCESS_SECRET")
    domain = "psz.world"
    name_ipv4 = "www"
    name_ipv6 = "www"

    try:
        client = AcsClient(accessKeyId, accessSecret, 'cn-hangzhou')

        def update(RecordId, RR, Type, Value):
            from aliyunsdkalidns.request.v20150109.UpdateDomainRecordRequest import UpdateDomainRecordRequest
            request = UpdateDomainRecordRequest()
            request.set_accept_format('json')
            request.set_RecordId(RecordId)
            request.set_RR(RR)
            request.set_Type(Type)
            request.set_Value(Value)
            response = client.do_action_with_exception(request)

        def add(DomainName, RR, Type, Value):
            from aliyunsdkalidns.request.v20150109.AddDomainRecordRequest import AddDomainRecordRequest
            request = AddDomainRecordRequest()
            request.set_accept_format('json')
            request.set_DomainName(DomainName)
            request.set_RR(RR)
            request.set_Type(Type)
            request.set_Value(Value)
            response = client.do_action_with_exception(request)

        if ipv4_flag == 1:
            request = DescribeSubDomainRecordsRequest()
            request.set_accept_format('json')
            request.set_DomainName(domain)
            request.set_SubDomain(name_ipv4 + '.' + domain)
            request.set_Type("A")
            response = client.do_action_with_exception(request)
            domain_list = json.loads(response)

            ip = urlopen('https://api-ipv4.ip.sb/ip', timeout=5).read()
            ipv4 = str(ip, encoding='utf-8')
            print(f"{time.ctime()}: 获取到IPv4地址：{ipv4}")

            if domain_list['TotalCount'] == 0:
                add(domain, name_ipv4, "A", ipv4)
                print(f"{time.ctime()}: 新建域名解析成功")
            elif domain_list['TotalCount'] == 1:
                if domain_list['DomainRecords']['Record'][0]['Value'].strip() != ipv4.strip():
                    update(domain_list['DomainRecords']['Record'][0]['RecordId'], name_ipv4, "A", ipv4)
                    print(f"{time.ctime()}: 修改域名解析成功")
                else:
                    print(f"{time.ctime()}: IPv4地址没变")
            elif domain_list['TotalCount'] > 1:
                from aliyunsdkalidns.request.v20150109.DeleteSubDomainRecordsRequest import DeleteSubDomainRecordsRequest
                request = DeleteSubDomainRecordsRequest()
                request.set_accept_format('json')
                request.set_DomainName(domain)
                request.set_RR(name_ipv4)
                request.set_Type("A")
                response = client.do_action_with_exception(request)
                add(domain, name_ipv4, "A", ipv4)
                print(f"{time.ctime()}: 修改域名解析成功")

        if ipv6_flag == 1:
            request = DescribeSubDomainRecordsRequest()
            request.set_accept_format('json')
            request.set_DomainName(domain)
            request.set_SubDomain(name_ipv6 + '.' + domain)
            request.set_Type("AAAA")
            response = client.do_action_with_exception(request)
            domain_list = json.loads(response)

            ip = urlopen('https://api-ipv6.ip.sb/ip', timeout=5).read()
            ipv6 = str(ip, encoding='utf-8')
            print(f"{time.ctime()}: 获取到IPv6地址：{ipv6}")

            if domain_list['TotalCount'] == 0:
                add(domain, name_ipv6, "AAAA", ipv6)
                print(f"{time.ctime()}: 新建域名解析成功")
            elif domain_list['TotalCount'] == 1:
                if domain_list['DomainRecords']['Record'][0]['Value'].strip() != ipv6.strip():
                    update(domain_list['DomainRecords']['Record'][0]['RecordId'], name_ipv6, "AAAA", ipv6)
                    print(f"{time.ctime()}: 修改域名解析成功")
                else:
                    print(f"{time.ctime()}: IPv6地址没变")
            elif domain_list['TotalCount'] > 1:
                from aliyunsdkalidns.request.v20150109.DeleteSubDomainRecordsRequest import DeleteSubDomainRecordsRequest
                request = DeleteSubDomainRecordsRequest()
                request.set_accept_format('json')
                request.set_DomainName(domain)
                request.set_RR(name_ipv6)
                request.set_Type("AAAA")
                response = client.do_action_with_exception(request)
                add(domain, name_ipv6, "AAAA", ipv6)
                print(f"{time.ctime()}: 修改域名解析成功")

        print(f"{time.ctime()}: 腳本運行成功，耗時 {time.time() - start_time:.2f} 秒")

    except Exception as e:
        print(f"{time.ctime()}: 腳本運行失敗，錯誤：{str(e)}")
        raise

if __name__ == "__main__":
    main()
```