Welcome to the DesignPattern wiki!

public class FactoryPattern {
    /**
     * 普通工厂模式的测试
     * 总结：凡是出现了大量的产品需要创建，并且具有共同的接口时，可以通过工厂方法模式进行创建。
     */
    @Test
    public void testSendFactory(){
        Sender sender = SendFactory.produce("mail");
        sender.send();

        sender = SendFactory.produce("sms");
        sender.send();
    }

    /**
     * 抽象工厂模式的测试
     * 总结：其实这个模式的好处就是，如果你现在想增加一个功能：则只需做一个实现类，实现Sender接口，同时做一个工厂类，
     *          实现Provider接口，就OK了，无需去改动现成的代码。这样做，拓展性较好！
     */
    @Test
    public void testAbstractFactory(){
        MailSendFactory mailSendFactory = new MailSendFactory();
        Sender mailSender = mailSendFactory.produce();
        mailSender.send();
    }
}

interface Sender{
    public void send();
}

class MailSender implements Sender{
    @Override
    public void send() {
        System.out.println("This is Mail Sender!");
    }
}

class SmsSender implements Sender{
    @Override
    public void send() {
        System.out.println("This is Sms Sender!");
    }
}

/**
 *  普通工厂模式，就是建立一个工厂类，对实现了同一接口的一些类进行实例的创建
 */
class SendFactory{
    public static Sender produce(String type){
        if("mail".equals(type)){
            return new MailSender();
        }else if("sms".equals(type)){
            return new SmsSender();
        }else{
            System.out.println("Please input right type!");
            return null;
        }
    }
}

/**
 * 抽象工厂模式(Abstract Factory)
 * 工厂方法模式有一个问题就是，类的创建依赖工厂类，也就是说，如果想要拓展程序，必须对工厂类进行修改，这违背了闭包原则，
 * 所以，从设计角度考虑，有一定的问题，如何解决？就用到抽象工厂模式，创建多个工厂类，这样一旦需要增加新的功能，直接增加
 * 新的工厂类就可以了，不需要修改之前的代码。
 */
interface Provider{
    public Sender produce();
}

class MailSendFactory implements Provider{
    @Override
    public Sender produce(){
        return new MailSender();
    }
}

class SmSSendFactory implements Provider{
    @Override
    public Sender produce(){
        return new SmsSender();
    }
}